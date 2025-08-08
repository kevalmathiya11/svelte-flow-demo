
<script lang="ts">
    import { Position, type NodeProps, Handle } from '@xyflow/svelte';

    let { id, data }: NodeProps = $props();
   
    // Access serviceName from the data prop
    let serviceName = $derived(data.serviceName || 'Service');
</script>

<div class="w-80 h-36 bg-indigo-500 rounded-3xl flex items-center justify-center shadow-2xl backdrop-blur-lg border border-dashed border-gray-200 relative">
    <!-- ADD id prop here -->
    <Handle type="target" position={Position.Left} id={`${id}-target`} />
    <Handle type="source" position={Position.Right} id={id}/>
    
    <div class="absolute top-2 left-2">
        <span class="text-2xl text-white">S</span>
    </div>
    <div class="text-white text-xl text-center font-bold">{serviceName}</div>
    
    <!-- Add source handle for outgoing connections -->
    <Handle type="source" position={Position.Right} id={`${id}-source`} />
</div>