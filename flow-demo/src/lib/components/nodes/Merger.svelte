<script lang="ts">
    import {Handle, Position, type NodeProps } from '@xyflow/svelte';

   let { id, data }: NodeProps = $props();
 </script>
<div class="w-80 h-36 bg-indigo-500 rounded-3xl shadow-lg flex items-center justify-center [clip-path:polygon(100%_80%,100%_20%,0%_0%,0%_100%)]">
    <Handle type="target" position={Position.Top} id={id}/>
    <Handle type="source" position={Position.Left} id={id}/>
    <div class="text-white font-bold text-xl text-center">
        <div>Merger</div>
    </div>
</div>
