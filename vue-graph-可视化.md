```
<template>
    <div style="width: 100%;height: 100%;">
        <svg version="1.1" xml:space="preserve" width="960" height="500"> </svg>
        <span class="chartTooltip hidden"><p><strong class="name"></strong></p></span>
    </div>
</template>
<script>
    export default {
        name: "graph",
        data() {
            return {
           // img: require('/static/images/logo.svg')
                graph : {
                    'nodes':[
                        {
                            name:'亚瑟',
                            type:"坦克"
                        },
                        {
                            name:'后羿',
                            type:'射手'
                        },
                        {
                            name:'虞姬',
                            type:"射手"
                        },
                        {
                            name:'荆轲',
                            type:"刺客"
                        },
                    ],
                    'edges':[
                        {source:0,target:1,relation:"type1",value:1.3},
                        {source:0,target:2,relation:"type2",value:1},
                        {source:0,target:3,relation:"type2",value:1},
                    ]
                }
            };
        },
        mounted() {
            // this.init_graph()
            this.build_graph()
        },

        methods:{
            
            build_graph(){
                var marge = {top:60,bottom:60,left:60,right:60}

                var svg = d3.select("svg")
                var width = svg.attr("width")
                var height = svg.attr("height")

                var g = svg.append("g").attr("transform","translate("+marge.top+","+marge.left+")");
                    
                //准备数据
                var nodes = this.graph.nodes;
                var edges = this.graph.edges;

                //设置一个color的颜色比例尺，为了让不同的扇形呈现不同的颜色
                var colorScale = d3.scaleOrdinal().domain(d3.range(nodes.length)).range(d3.schemeCategory10);
                
                //新建一个力导向图
                var forceSimulation = d3.forceSimulation()
                    .force("link",d3.forceLink())
                    .force("charge",d3.forceManyBody().strength(-400))
                    .force("center",d3.forceCenter());;
                    
                //初始化力导向图，也就是传入数据
                //生成节点数据
                forceSimulation.nodes(nodes)
                    .on("tick", ticked);//这个函数很重要，后面给出具体实现和说明
                //生成边数据
                forceSimulation.force("link")
                    .links(edges)
                    .distance(function(d){//每一边的长度
                        return 200//d.value*100;
                    })    	
                //设置图形的中心位置	
                forceSimulation.force("center")
                    .x(width/2)
                    .y(height/2);

                //添加defs标签
                var defs = svg.append("defs");
                //添加marker标签及其属性
                var arrow_path = "M2,2 L10,6 L2,10 L6,6 L2,2";
                var arrowMarker = defs.append("marker")
                    .attr("id", "arrow")
                    .attr("markerUnits","strokeWidth")
                    .attr("markerWidth",9)
                    .attr("markerHeight",9)
                    .attr("viewBox","0 0 12 12")
                    .attr("refX",25)
                    .attr("refY",6)
                    .attr("orient","auto")
                    .append("path")
                    .attr("d",arrow_path)
                    .attr("fill","#111")

                //有了节点和边的数据后，我们开始绘制
                //绘制边
                var links = g.append("g")
                    .selectAll("line")
                    .data(edges)
                    .enter()
                    .append("line")
                    .attr("stroke",function(d,i){
                        return colorScale(i);
                    })
                    .attr("id",function(d,i) {return 'edge'+i})
                    .attr('marker-end','url(#arrow)')
                    .attr("stroke-width",2);

                //边路径
                var edgepaths = g.append("g").selectAll(".edgepath")
                    .data(edges)
                    .enter()
                    .append('path')
                    .attr('d', function(d) {return 'M '+d.source.x+' '+d.source.y+' L '+ d.target.x +' '+d.target.y})
                    .attr('id', function(d,i) {return 'edgepath'+i})
                    .style("pointer-events", "none");

                //绘制边文本
                var linksText = g.append("g").selectAll("edgelabel")
                    .data(edges)
                    .enter()
                    .append("text")
                    // .text(function(d){
                    //     return d.relation;
                    // })
                    .style("pointer-events", "none")
                    .attr('class', 'edgelabel')
                    .attr('id', function(d,i){return 'edgelabel'+i})
                    .attr('dx', 40)
                    .attr('dy',0)
                    .attr('fill','#aaa')
                    .attr("font-size", 10)
                    
                    linksText.append('textPath')
                        .attr('xlink:href',function(d,i) {return '#edgepath'+i})
                        .style("pointer-events", "none")
                        .text(function(d){
                            return d.relation;
                        })
                
                //绘制节点
                //老规矩，先为节点和节点上的文字分组
                var gs = g.selectAll(".circleText")
                    .data(nodes)
                    .enter()
                    .append("g")
                    .attr("transform",function(d,i){
                        var cirX = d.x;
                        var cirY = d.y;
                        return "translate("+cirX+","+cirY+")";
                    })
                    .call(d3.drag()
                        .on("start",started)
                        .on("drag",dragged)
                        .on("end",ended)
                    );
                //绘制节点
                gs.append("circle")
                    .attr("r",25)
                    .attr("fill",function(d,i){
                        return colorScale(i);
                    })
                    .on('mouseover', function(d) {
                        d3.select(this).transition().duration(200).attr('r', 30)
                        
                        var chartTooltip = d3
                            .select(".chartTooltip")
                            .style("left", (d3.event.pageX)+ "px")
                            .style("top", (d3.event.pageY+10) + "px")
                            .style('opacity', 1.0);
                        // 更新浮层内容
                        chartTooltip.select(".name").text(d.name);
                        // 移除浮层hidden样式，展示浮层
                        chartTooltip.classed("hidden", false);
                    })
                    .on('mouseout', function() {
                        d3.select(this).transition().duration(200).attr('r', 25);
                        d3.select(".chartTooltip").classed("hidden", true);
                    });
                //文字
                gs.append("text")
                    .style('fill','#fff')
                    .attr("text-anchor", "middle")
                    .text(function(d){
                        return d.name;
                    })
                
                function ticked(){
                    links
                        .attr("x1",function(d){return d.source.x;})
                        .attr("y1",function(d){return d.source.y;})
                        .attr("x2",function(d){return d.target.x;})
                        .attr("y2",function(d){return d.target.y;});
                        
                    linksText
                        .attr('d', function(d) { var path='M '+d.source.x+' '+d.source.y+' L '+ d.target.x +' '+d.target.y;
                                           return path});
                        
                    edgepaths.attr('d', function(d) { var path='M '+d.source.x+' '+d.source.y+' L '+ d.target.x +' '+d.target.y;
                                           return path});    
                        
                    gs
                        .style("font-size", "10px")
                        .attr("transform", function(d) { return "translate(" + d.x + "," + d.y + ")"; });
                }

                function started(d){
                    if(!d3.event.active){
                        forceSimulation.alphaTarget(0.8).restart();
                    }
                    d.fx = d.x;
                    d.fy = d.y;
                }
                
                function dragged(d){
                    d.fx = d3.event.x;
                    d.fy = d3.event.y;
                }
                function ended(d){
                    if(!d3.event.active){
                        forceSimulation.alphaTarget(0);
                    }
                    d.fx = null;
                    d.fy = null;
                }   
            }
        }
    }
</script>
<style>
.chartTooltip {
  /* position: absolute; */
  width: 100%;
  height: auto;
  /* padding: 10px; */
  font-family:simsun;
  text-align: center;
  box-sizing: border-box;
  /* background-color: white; */
  /* border-radius: 5px; */
  /* box-shadow: 2px 2px 5px rgba(0, 0, 0, 0.4); */
  pointer-events: none;
}
.chartTooltip.hidden {
  display: none;
}
.chartTooltip p {
  margin: 0;
  font-size: 12px;
  color:blue;
  line-height: 20px;
  word-wrap: break-word;
}
</style>


```