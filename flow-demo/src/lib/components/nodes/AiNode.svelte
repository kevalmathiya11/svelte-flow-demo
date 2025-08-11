<script lang="ts">
    import { Handle,Position, type NodeProps } from '@xyflow/svelte';

   let { id, data }: NodeProps = $props();

   let aiNodeType = $derived(data.displayTitle || 'AI Node');

 </script>

<div id={id} class="w-40 h-18 bg-indigo-500 rounded-3xl flex items-center justify-center shadow-2xl backdrop-blur-lg border border-white/20 relative">
    <Handle type="target" position={Position.Top} id={id}/>
    <Handle type="source" position={Position.Bottom} id={id}/>
    <div class="absolute top-1 left-1">
      <span class="text-sm">🤖</span>
    </div>
    <div class="text-white text-sm font-bold text-center">{aiNodeType}</div>
    <!-- <div>data</div> -->
  </div>

 
 