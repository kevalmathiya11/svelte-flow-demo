<script lang="ts">
    import { Position, type NodeProps, Handle } from '@xyflow/svelte';

    let { id, data }: NodeProps = $props();
   
    // Use displayTitle first, then serviceName, then fallback to 'Service'
    let serviceName = $derived(data.displayTitle || 'Service');
</script>

<div class="w-40 h-18 bg-indigo-500 rounded-3xl flex items-center justify-center shadow-2xl backdrop-blur-lg border border-dashed border-gray-200 relative">
    <!-- Input handle -->
    <Handle type="target" position={Position.Top} id={id} />
    <Handle type="source" position={Position.Bottom} id={id} />

    
    <div class="absolute top-1 left-1">
        <span class="text-sm font-bold text-white">S</span>
    </div>
    
    <div class="text-white text-sm text-center font-bold">{serviceName}</div>
    
    <!-- Output handle -->
    <!-- <Handle type="source" position={Position.Right} id={`${id}-source`} /> -->
</div>