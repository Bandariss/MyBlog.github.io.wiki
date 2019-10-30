在之前，我基本上了解了最小生成树的prim过程。今天我在网上找到一段用map实现prim算法的代码，看了一个小时才算是看懂了代码。
原文链接：[最小生成树总结版](https://blog.csdn.net/xushiyu1996818/article/details/90475757)

## 代码如下
```java
public List<Edge> generateMinTreePrim(T first){
		//存储最小生成树构成的边
		List<Edge> result=new LinkedList<>();
		//首先建立map，key为vertex，value为edge
		HashMap<Vertex<T>, Edge> map=new HashMap<>();
		Iterator<Vertex<T>> vertexIterator=getVertexIterator();
		Vertex<T> vertex;
		Edge edge;
		while(vertexIterator.hasNext()){
			//一开始，value为edge的两端的都为自己，weight=maxDouble
			vertex=vertexIterator.next();
			edge=new Edge(vertex, vertex, Double.MAX_VALUE);
			map.put(vertex, edge);
		}
		//first是构成最小生成树的起点的标识
		vertex=vertexMap.get(first);
		if(vertex==null){
			System.out.println("没有节点："+first);
			return result;
		}
		//所有不在生成树中的节点，都是map的key,如果map为空，代表所有节点都在树中
		while(!map.isEmpty()){
			//这次循环要加入生成树的节点为vertex，边为vertex对应的edge（也就是最小的边）
			edge=map.get(vertex);
			//每将一个结点j加入了树A，首先从map中去除这个节点
			map.remove(vertex);
			result.add(edge);
			System.out.println("生成树加入边，顶点："+vertex.getLabel()+
					" ，边的终点是："+edge.getEndVertex().getLabel()+" ，边的权值为： "+edge.getWeight());;
			//如果是第一个节点，对应的边是到自己的，删除
			if(vertex.getLabel().equals(first)){
				result.remove(edge);
			}
			//然后看map中剩余的节点到节点j的距离，如果这个边的距离小于之前边的距离，就将边替换成这个到节点j的边
			//在遍历替换中，同时发现距离最短的边minEdge
			Edge minEdge=new Edge(vertex, vertex, Double.MAX_VALUE);
			for(Vertex<T> now:map.keySet()){
				edge=map.get(now);
				//newEdge为now到节点j的边
				Edge newEdge=now.hasNeighbourVertex(vertex);
				if(newEdge!=null&&newEdge.getWeight()<edge.getWeight()){
					//如果这个边的距离小于之前边的距离，就将边替换成这个到节点j的边
					edge=newEdge;
					map.put(now, edge);
				}
				if(edge.getWeight()<minEdge.getWeight()){
					//更新minEdge
					minEdge=edge;
				}
			}
			//这里设定边的方向是不在树上的v（为起始点）到树上的u
			//这条边的起始点是不在树上的，是下一个加入生成树的节点
			vertex=minEdge.getBeginVertex();			
		}		
		return result;
	}
```


   我们知道，prim算法的关键是找到离当前生成树最近的点，在这段代码中，我们用map来存储。其中key为不在当前生成树的点，value为该点到生成树最短的距离。这样我们只需要遍历map即可找到最近的点和边。

   第一步我们先对map进行初始化，此时key包含有所有顶点，但value中的edge=new Edge(vertex, vertex, Double.MAX_VALUE);这时我们便可以以指定的first开始我们的循环。循环的目的应当是不断地更新map(即把map中的点一个个删除加入到生成树中直至map为空，并且更新剩余点的edge)，最终把最短边加入到结果result。

   从第一次循环看起，第一个点取出并从map中删除。接下来遍历map中剩余的键值对，这里用到了[keySet方法](https://blog.csdn.net/qq_30507287/article/details/80488512)。经过第一次循环后value更新为点到第一个点的距离，minEdge为到第一个点的最短边。

  第二次循环时，会先在map中删去刚刚得到的最短边的点。关键在于如下代码中：
```java
for(Vertex<T> now:map.keySet()){
				edge=map.get(now);
				//newEdge为now到节点j的边
				Edge newEdge=now.hasNeighbourVertex(vertex);
				if(newEdge!=null&&newEdge.getWeight()<edge.getWeight()){
					//如果这个边的距离小于之前边的距离，就将边替换成这个到节点j的边
					edge=newEdge;
					map.put(now, edge);
				}
```
这次循环前，map中的value为所有点到第一个点的距离。在第二次循环中，我们会将到新加入到生成树中的点到map中点的距离与map中原有的value进行比较，最终得到最短的edge，这时用put方法即可对原有值覆盖。该过程通过循环不断重复，这样map中value存储的就一直是未在生成树中的点到当前生成树的最短距离。

找到minEdge就比较简单了，只需要遍历map，找到最小值即可。