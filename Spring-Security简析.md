#  Spring Security简单分析
  #### "Spring Security has an architecture that is designed to separate authentication from authorization, and has strategies and extension points for both."
  Spring Security的核心有两个，一个是登陆验证，一个是资源访问验证。因此就产生了登陆验证拦截器AuthenticationProcessingFilter和资源管理拦截器AbstractSecurityInterceptor。而这两个拦截器是无法靠自己单独工作的，他们要一些组件来实现，所以就有了AuthenticationManager、accessDecisionManager等组件。
  在这里我结合之前在github上学习的[微人事](https://github.com/lenve/vhr)简单分析一下spring security。
***

### 一.权限数据库的设计
![](https://raw.githubusercontent.com/wiki/lenve/vhr/doc/p274.png)
 
1.hr表是用户表，存放了用户的基本信息。
 
2.role是角色表，name字段表示角色的英文名称，按照SpringSecurity的规范，将以ROLE_开始，nameZh字段表示角色的中文名称。
在这个项目中，只要访问者的role在访问所需的roles中，即可成功访问。

3.menu_role,hr_role为中间表，用于联系hr，role，menu三个表

### 二.用户role设计

**原理**：在后面的登录中，我们需要获取Hr类对应的role。在Spring Security中，我们只需要用UserDetails封装对象，再使用UserDetailsService来获取对象信息即可。


我们首先需要定义一个实现UserDetails接口的用户类
```java
public class Hr implements UserDetails {
    private Long id;
    private String name;
    private String phone;
    private String telephone;
    private String address;
    private boolean enabled;
    private String username;
    private String password;
    private String remark;
    private List<Role> roles;
    private String userface;
	//getter/setter省略
}
```
根据上面的校验逻辑，我们需要得到用户的roles列表才能在后面进行校验。因此我们实现getAuthorities方法获取当前用户所具有的角色，构造SimpleGrantedAuthority然后返回。
```java
@Override
public Collection<? extends GrantedAuthority> getAuthorities() {
    List<GrantedAuthority> authorities = new ArrayList<>();
    for (Role role : roles) {
        authorities.add(new SimpleGrantedAuthority(role.getName()));
    }
    return authorities;
}
```
同时，我们还需要创建HrService，用来执行登录等操作，HrService需要实现UserDetailsService接口，为了获取用户信息，我们override了loadbyusername方法。具体代码如下：
```java
@Service
@Transactional
public class HrService implements UserDetailsService {

    @Autowired
    HrMapper hrMapper;

    @Override
    public UserDetails loadUserByUsername(String s) throws UsernameNotFoundException {
        Hr hr = hrMapper.loadUserByUsername(s);
        if (hr == null) {
            throw new UsernameNotFoundException("用户名不对");
        }
        return hr;
    }
}
```

### 三.资源role设计
FilterInvocationSecurityMetadataSource接口所要实现的功能就是根据Url，获取访问该Url所需要的全部权限
因此这里我们通过一个 UrlFilterInvocationSecurityMetadataSource类实现该接口
```java
@Component
public class UrlFilterInvocationSecurityMetadataSource implements FilterInvocationSecurityMetadataSource {
    @Autowired
    MenuService menuService;
    AntPathMatcher antPathMatcher = new AntPathMatcher();

    @Override
    public Collection<ConfigAttribute> getAttributes(Object o) throws IllegalArgumentException {
        //获取请求地址
        String requestUrl = ((FilterInvocation) o).getRequestUrl();
        if ("/login_p".equals(requestUrl)) {
            return null;
        }
        List<Menu> allMenu = menuService.getAllMenu();
        for (Menu menu : allMenu) {
            if (antPathMatcher.match(menu.getUrl(), requestUrl)&&menu.getRoles().size()>0) {
                List<Role> roles = menu.getRoles();
                int size = roles.size();
                String[] values = new String[size];
                for (int i = 0; i < size; i++) {
                    values[i] = roles.get(i).getName();
                }
                return SecurityConfig.createList(values);
            }
        }
        //没有匹配上的资源，都是登录访问
        return SecurityConfig.createList("ROLE_LOGIN");
    }

    @Override
    public Collection<ConfigAttribute> getAllConfigAttributes() {
        return null;
    }

    @Override
    public boolean supports(Class<?> aClass) {
        return FilterInvocation.class.isAssignableFrom(aClass);
    }
}
```
这段代码的核心是先用menuService从menu表中查出url pattern（即匹配规则/admin/**）与role之间的关系，查询得到一个List,List中menu即拥有上面两个属性。接下来只需要不断匹配即可查询到访问的url所需的roles了。
tips：当查询的roles为空时，设置一个登陆访问的逻辑即可。

### 四.自定义AccessDecisionManager
这一部分主要是用来检验用户是否具有权限，这里有两个条件：
1.该url仅需登陆即可访问，此时只需验证用户是否登陆即可。
2.若不满足1，则需要用户的role与url所需的role匹配,但只需要用户的role其中之一与url所需role的其中之一匹配即可成功访问。
```java
@Component
public class UrlAccessDecisionManager implements AccessDecisionManager {
    @Override
    public void decide(Authentication authentication, Object o, Collection<ConfigAttribute> collection) throws AccessDeniedException, AuthenticationException {
        Iterator<ConfigAttribute> iterator = collection.iterator();
        while (iterator.hasNext()) {
            ConfigAttribute ca = iterator.next();
            //当前请求需要的权限
            String needRole = ca.getAttribute();
            if ("ROLE_LOGIN".equals(needRole)) {
                if (authentication instanceof AnonymousAuthenticationToken) {
                    throw new BadCredentialsException("未登录");
                } else
                    return;
            }
            //当前用户所具有的权限
            Collection<? extends GrantedAuthority> authorities = authentication.getAuthorities();
            for (GrantedAuthority authority : authorities) {
                if (authority.getAuthority().equals(needRole)) {
                    return;
                }
            }
        }
        throw new AccessDeniedException("权限不足!");
    }

    @Override
    public boolean supports(ConfigAttribute configAttribute) {
        return true;
    }

    @Override
    public boolean supports(Class<?> aClass) {
        return true;
    }
}
```

### 五.自定义不匹配时的403错误响应
```java
@Component
public class AuthenticationAccessDeniedHandler implements AccessDeniedHandler {
    @Override
    public void handle(HttpServletRequest httpServletRequest, HttpServletResponse resp, AccessDeniedException e) throws IOException, ServletException {
        resp.setStatus(HttpServletResponse.SC_FORBIDDEN);
        resp.setCharacterEncoding("UTF-8");
        PrintWriter out = resp.getWriter();
        out.write("{\"status\":\"error\",\"msg\":\"权限不足，请联系管理员!\"}");
        out.flush();
        out.close();
    }
}
```

### 六.webconfig配置
1.通过
```java
@Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(hrService).passwordEncoder(new BCryptPasswordEncoder());//userDetailsService验证，获取用户的role;
    }
```
配置user的权限获取方法。

2.在configure(HttpSecurity http)方法中，通过withObjectPostProcessor将刚刚创建的UrlFilterInvocationSecurityMetadataSource和UrlAccessDecisionManager注入进来。到时候，请求都会经过刚才的过滤器（除了configure(WebSecurity web)方法忽略的请求）。

