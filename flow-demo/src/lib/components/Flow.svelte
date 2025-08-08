<script lang="ts">
  import { Background, BackgroundVariant, SvelteFlow,Controls } from '@xyflow/svelte';
  import StartNode from './nodes/StartNode.svelte';
  import AiNode from './nodes/AiNode.svelte';
  import Merger from './nodes/Merger.svelte';
  import ServiceNode from './nodes/ServiceNode.svelte';
  import Splitter from './nodes/Splitter.svelte';
  import SimpleNode from './nodes/SimpleNode.svelte';
  
  import '@xyflow/svelte/dist/style.css';
  // import 'tailwind.css';
  

  const nodeTypes = { startNode: StartNode,aiNode: AiNode,merger: Merger ,serviceNode : ServiceNode,splitter : Splitter,
    simpleNode:SimpleNode
   };
 

  
 
   let nodes = $state.raw([
  { id: '1', type:'startNode', position: { x: 0, y: 100 }, data: { url: "https://example.com" } },
  { id: '2', type:'serviceNode', position: { x: 200, y: 100 }, data: {serviceName: "Selector"} },
  { id: '3', type:'serviceNode', position: { x: 400, y: 100 }, data: {serviceName: "Scraper"} },
  { id: '4', type:'splitter', position: { x: 600, y: 50 }, data: {} },
  { id: '5', type:'merger', position: { x: 600, y: 150 }, data: {} },
  { id: '6', type:'simpleNode', position: { x: 800, y: 100 }, data: {work: "HTML Formatter"} },
  { id: '7', type:'aiNode', position: { x: 1000, y: 100 }, data: {} },
]);
 
  let edges = $state.raw([
    { id: 'e1-2', source: '1', target: '2',animated:true ,style:'stroke:#9ca3af',},
    { id: 'e2-3', source: '2', target: '3' },
    { id: 'e3-4', source: '3', target: '4' },
    { id: 'e4-5', source: '4', target: '5' },
    { id: 'e5-6', source: '5', target: '6' },
    { id: 'e6-7', source: '6', target: '7' },
  ]);

  // console.log(nodes,edges)
</script>
 
<div class="w-screen h-screen">
  <SvelteFlow bind:nodes bind:edges  {nodeTypes} fitView>
   
    <Background
    bgColor="#e5e7eb"
    patternColor="#9CA3AF"
    variant={BackgroundVariant.Cross}
    />
    <Controls/>
    
  </SvelteFlow>

</div>