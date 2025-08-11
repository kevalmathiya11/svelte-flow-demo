<script lang="ts">
     import { Position, type NodeProps,Handle } from '@xyflow/svelte';
 
    let { id, data }: NodeProps = $props();
   let startNodeType = $derived(data.displayTitle || 'Start Node');

  </script>

    <div class="w-40 h-18 bg-indigo-500 rounded-l-full flex items-center justify-center shadow-2xl backdrop-blur-lg border border-white/20">
        <Handle type="source" position={Position.Bottom} id={id} />
        <div class="flex flex-col space-y-3 w-full max-w-xs px-8">
            <label for="url2" class="text-white font-bold text-sm tracking-wider">{startNodeType}</label>
            <div class="relative">
                <input 
                    id={id}
                    readonly 
                    type="url" 
                    value={data.url}
                    
                    class="w-full bg-white/10 backdrop-blur-md border-2 border-white/20 rounded-xl px-2  text-white placeholder-white/60 focus:outline-none focus:border-white/50 focus:bg-white/20 transition-all duration-300"
                >
                <div class="absolute right-3 top-1/2 transform -translate-y-1/2">
                    <svg class="w-5 h-5 text-white/60" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1"></path>
                    </svg>
                </div>
            </div>
        </div>
    </div>

  
  