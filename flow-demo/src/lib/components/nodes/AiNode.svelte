<script lang="ts">
    import { Handle,Position, type NodeProps } from '@xyflow/svelte';

   let { id, data }: NodeProps = $props();
 </script>

<div id={id} class="w-80 h-36 bg-indigo-500 rounded-3xl flex items-center justify-center shadow-2xl backdrop-blur-lg border border-white/20 relative">
    <Handle type="target" position={Position.Right} id={id}/>
    <!-- <Handle type="source" position={Position.Right} id={id}/> -->
    <div class="absolute top-2 left-2">
      <span class="text-2xl">🤖</span>
    </div>
    <div class="text-white text-2xl text-center">Catagory Selection</div>
    <!-- <div>data</div> -->
  </div>

 
 