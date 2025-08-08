<script lang="ts">
    import {Handle, Position, type NodeProps } from '@xyflow/svelte';

   let { id, data }: NodeProps = $props();
   let work = $derived( data.work || "work")
 </script>

<div class="w-80 h-36 bg-indigo-500 rounded-3xl flex items-center justify-center shadow-2xl backdrop-blur-lg border border-white/20 relative">
    <Handle type="target" position={Position.Right} id={id}/>
    <Handle type="source" position={Position.Left} id={id}/>
          <div class="text-white font-bold text-xl text-center">{work}</div>
</div>
