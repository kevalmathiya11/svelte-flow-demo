<script lang="ts">
    import {Handle, Position, type NodeProps } from '@xyflow/svelte';

   let { id, data }: NodeProps = $props();
   let simpleNodeType = $derived(data.displayTitle || 'Simple Node');

 </script>

<div class="w-40 h-18 bg-indigo-500 rounded-3xl flex items-center justify-center shadow-2xl backdrop-blur-lg border border-white/20 relative">
    <Handle type="target" position={Position.Top} id={id}/>
    <Handle type="source" position={Position.Bottom} id={id}/>
          <div class="text-white font-bold text-sm text-center">{simpleNodeType}</div>
</div>
