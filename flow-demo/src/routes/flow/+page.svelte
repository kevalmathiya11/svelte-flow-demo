<script lang="ts">
    
  import { 
        SvelteFlow, 
        Controls, 
        Background, 
        type Node, 
        type Edge, 
        type Connection,
        BackgroundVariant
      } from '@xyflow/svelte';
  import StartNode from '$lib/components/nodes/StartNode.svelte';
  import AiNode from '$lib/components/nodes/AiNode.svelte';
  import Merger from '$lib/components/nodes/Merger.svelte';
  import ServiceNode from '$lib/components/nodes/ServiceNode.svelte';
  import SimpleNode from '$lib/components/nodes/SimpleNode.svelte';
  import Splitter from '$lib/components/nodes/Splitter.svelte';
  
      import '@xyflow/svelte/dist/style.css';
    
      // Define the node types mapping
      const nodeTypes = {
        simple: SimpleNode,
        ai: AiNode,
        merger: Merger,
        splitter: Splitter,
        service: ServiceNode,
        start: StartNode
      };

      // Define subtypes for each node type
      const nodeSubtypes = {
        ai: ['category-selection'] as const,
        simple: ['html-formatter'] as const,
        service: ['selector', 'scraper'] as const,
        start: ['domain-url'] as const,
        merger: [] as const, // No subtypes
        splitter: [] as const // No subtypes
      };
    
      // Types
      type NodeSubtype = 'category-selection' | 'html-formatter' | 'selector' | 'scraper' | 'domain-url';
      
      interface FlowData {
        nodes: Node[];
        edges: Edge[];
      }
    
      // Reactive variables
      let nodes: Node[] = [];
      let edges: Edge[] = [];
    
      // UI state
      let selectedNodeType: 'simple' | 'ai'| 'merger' |'splitter'|'service'|'start'= 'simple';
      let selectedSubtype: NodeSubtype | '' | undefined = '';
      let sourceNodeId = '';
      let targetNodeId = '';
      let selectedElements: string[] = [];
      let jsonInput = '';
      let showSaveModal = false;
      let savedJson = '';
    
      let nodeCounter = 1;
    
      // Get unique node IDs for dropdowns
      $: nodeIds = nodes.map(node => node.id);

      // Get available subtypes for selected node type
      $: availableSubtypes = nodeSubtypes[selectedNodeType] || [];

      // Reset subtype when node type changes - FIX: Ensure proper initialization
      $: {
        if (selectedNodeType) {
          const subtypes = nodeSubtypes[selectedNodeType];
          if (subtypes.length > 0) {
            // Only reset if current subtype is not valid for new node type
            if (!subtypes.includes(selectedSubtype as never)) {
              selectedSubtype = subtypes[0];
            }
          } else {
            selectedSubtype = '';
          }
        }
      }

      // Check if current node type has subtypes
      $: hasSubtypes = availableSubtypes.length > 0;
    
      // Add a new node
      function addNode() {
        // Format subtype for display (capitalize and replace hyphens with spaces)
        const formatSubtype = (subtype: string) => {
          return subtype.split('-').map(word => 
            word.charAt(0).toUpperCase() + word.slice(1)
          ).join(' ');
        };

        const nodeLabel = hasSubtypes && selectedSubtype
          ? `${selectedNodeType.charAt(0).toUpperCase() + selectedNodeType.slice(1)} - ${formatSubtype(selectedSubtype)} ${nodeCounter}`
          : `${selectedNodeType.charAt(0).toUpperCase() + selectedNodeType.slice(1)} Node ${nodeCounter}`;

        // Determine the display title - use subtype if available, otherwise use node type
        const displayTitle = hasSubtypes && selectedSubtype
          ? formatSubtype(selectedSubtype)
          : selectedNodeType.charAt(0).toUpperCase() + selectedNodeType.slice(1);

        const newNode: Node = {
          id: `node_${nodeCounter}`,
          type: selectedNodeType,
          position: { 
            x: Math.random() * 400 + 100, 
            y: Math.random() * 300 + 100 
          },
          data: { 
            label: nodeLabel,
            title: nodeLabel,
            displayTitle: displayTitle, // This will be used by the node components
            description: hasSubtypes && selectedSubtype 
              ? `This is a ${selectedNodeType} node with ${formatSubtype(selectedSubtype)} subtype`
              : `This is a ${selectedNodeType} node`,
            subtype: selectedSubtype || null, // Store the subtype
            // Node-specific properties for backwards compatibility
            serviceName: selectedNodeType === 'service' ? displayTitle : undefined,
            // Add any additional data your custom nodes might need
          }
        };
    
        nodes = [...nodes, newNode];
        nodeCounter++;
      }

      // Helper function to check if edge already exists
      function edgeExists(source: string, target: string): boolean {
        return edges.some(
          (edge) => edge.source === source && edge.target === target
        );
      }

      // Helper function to create edge ID
      function createEdgeId(source: string, target: string): string {
        return `edge_${source}_${target}`;
      }
    
      // Add edge manually via dropdowns
      function addEdgeManually() {
        if (!sourceNodeId || !targetNodeId || sourceNodeId === targetNodeId) {
          alert('Please select different source and target nodes');
          return;
        }
    
        // Check if edge already exists
        if (edgeExists(sourceNodeId, targetNodeId)) {
          alert('Edge already exists between these nodes');
          return;
        }

        const newEdge: Edge = {
          id: createEdgeId(sourceNodeId, targetNodeId),
          source: sourceNodeId,
          target: targetNodeId,
          type: 'default',
          sourceHandle: null,
          targetHandle: null
        };

        edges = [...edges, newEdge];
        
        // Reset dropdowns
        sourceNodeId = '';
        targetNodeId = '';
      }
    
      // Handle connection via drag and drop - FIXED VERSION
      function onConnect(connection: Connection) {
        // Validate connection
        if (!connection.source || !connection.target) {
          console.warn('Invalid connection: missing source or target');
          return;
        }

        if (connection.source === connection.target) {
          console.warn('Cannot connect node to itself');
          return;
        }

        // Check if edge already exists to prevent duplicates
        if (edgeExists(connection.source, connection.target)) {
          console.warn('Edge already exists between these nodes');
          return;
        }

        const newEdge: Edge = {
          id: createEdgeId(connection.source, connection.target),
          source: connection.source,
          target: connection.target,
          type: 'default',
          sourceHandle: connection.sourceHandle ?? null,
          targetHandle: connection.targetHandle ?? null
        };
        
        edges = [...edges, newEdge];
      }
    
      // Delete selected elements
      function deleteSelected() {
        if (selectedElements.length === 0) {
          alert('No elements selected');
          return;
        }
    
        // Remove selected nodes and their connected edges
        const selectedNodeIds = selectedElements.filter(id => nodes.some(node => node.id === id));
        
        nodes = nodes.filter((node) => !selectedElements.includes(node.id));
        
        // Remove selected edges and edges connected to deleted nodes
        edges = edges.filter((edge) => 
          !selectedElements.includes(edge.id) && 
          !selectedNodeIds.includes(edge.source) && 
          !selectedNodeIds.includes(edge.target)
        );
        
        selectedElements = [];
      }
    
      // Save flow to JSON
      function saveFlow() {
        const flowData: FlowData = {
          nodes: nodes,
          edges: edges
        };
        savedJson = JSON.stringify(flowData, null, 2);
        showSaveModal = true;
      }
    
      // Load flow from JSON
      function loadFlow() {
        try {
          const flowData: FlowData = JSON.parse(jsonInput);
          
          if (!flowData.nodes || !flowData.edges) {
            throw new Error('Invalid JSON format');
          }
    
          nodes = flowData.nodes;
          edges = flowData.edges;
          
          // Update counter to avoid ID conflicts
          const maxId = Math.max(
            ...flowData.nodes
              .map(n => parseInt(n.id.replace('node_', '')))
              .filter(n => !isNaN(n)),
            0
          );
          nodeCounter = maxId + 1;
          
          jsonInput = '';
          selectedElements = [];
          alert('Flow loaded successfully!');
        } catch (error) {
          alert('Invalid JSON format');
        }
      }
    
      // Clear all
      function clearFlow() {
        nodes = [];
        edges = [];
        selectedElements = [];
        nodeCounter = 1;
      }
    
      // Copy JSON to clipboard
      function copyToClipboard() {
        navigator.clipboard.writeText(savedJson).then(() => {
          alert('JSON copied to clipboard!');
        });
      }
  
      // Handle node click for selection
      function handleNodeClick({ node, event }: { node: Node; event: MouseEvent | TouchEvent }) {
        const clickedNode = node;
        const domEvent = event as MouseEvent;
        const isSelected = selectedElements.includes(clickedNode.id);
        
        if (domEvent.ctrlKey || domEvent.metaKey) {
          // Multi-select with Ctrl/Cmd
          if (isSelected) {
            selectedElements = selectedElements.filter((id) => id !== clickedNode.id);
          } else {
            selectedElements = [...selectedElements, clickedNode.id];
          }
        } else {
          // Single select
          selectedElements = isSelected ? [] : [clickedNode.id];
        }
        
        // Update node selection state
        nodes = nodes.map(node => ({
          ...node,
          selected: selectedElements.includes(node.id)
        }));
      }
  
      // Handle edge click for selection
      function handleEdgeClick({ edge, event }: { edge: Edge; event: MouseEvent }) {
        const clickedEdge = edge;
        const domEvent = event;
        const isSelected = selectedElements.includes(clickedEdge.id);
        
        if (domEvent.ctrlKey || domEvent.metaKey) {
          // Multi-select with Ctrl/Cmd
          if (isSelected) {
            selectedElements = selectedElements.filter((id) => id !== clickedEdge.id);
          } else {
            selectedElements = [...selectedElements, clickedEdge.id];
          }
        } else {
          // Single select
          selectedElements = isSelected ? [] : [clickedEdge.id];
        }
        
        // Update edge selection state
        edges = edges.map(edge => ({
          ...edge,
          selected: selectedElements.includes(edge.id)
        }));
      }
  
      // Handle pane click to clear selection
      function handlePaneClick() {
        selectedElements = [];
        nodes = nodes.map(node => ({ ...node, selected: false }));
        edges = edges.map(edge => ({ ...edge, selected: false }));
      }
  
      // Handle delete key press
      function handleKeyDown(event: KeyboardEvent) {
        if (event.key === 'Delete' || event.key === 'Backspace') {
          deleteSelected();
        }
      }

      // Initialize selectedSubtype on component mount
      $: if (selectedNodeType === 'service' && !selectedSubtype) {
        selectedSubtype = 'selector'; // Default to first option
      }
    </script>
    
    <svelte:window on:keydown={handleKeyDown} />
    
    <div class="h-screen flex flex-col">
      <!-- Top Toolbar -->
      <div class="bg-white border border-s border-gray-200 p-4 rounded-xl ">
        <div class="flex flex-wrap items-center gap-4">
          <!-- Add Node Section -->
          <div class="flex items-center gap-2 px-3 py-2 bg-blue-50 rounded-lg">
            <label class="text-sm font-medium text-blue-900">Node Type:</label>
            <select 
              bind:value={selectedNodeType}
              class="px-2 py-1 border border-blue-200 rounded text-sm bg-white focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="start">Start</option>
              <option value="simple">Simple</option>
              <option value="ai">AI</option>
              <option value="merger">Merger</option>
              <option value="splitter">Splitter</option>
              <option value="service">Service</option>
            </select>

            <!-- Subtype dropdown - only show if current node type has subtypes -->
            {#if hasSubtypes}
              <label class="text-sm font-medium text-blue-900 ml-2">Subtype:</label>
              <select 
                bind:value={selectedSubtype}
                class="px-2 py-1 border border-blue-200 rounded text-sm bg-white focus:outline-none focus:ring-2 focus:ring-blue-500"
              >
                {#each availableSubtypes as subtype}
                  <option value={subtype}>
                    {subtype.split('-').map(word => word.charAt(0).toUpperCase() + word.slice(1)).join(' ')}
                  </option>
                {/each}
              </select>
            {/if}
            
            <button 
              on:click={addNode}
              class="px-3 py-1 bg-blue-600 text-white rounded text-sm hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              Add Node
            </button>
          </div>
    
          <!-- Add Edge Section -->
          <div class="flex items-center gap-2 bg-green-50 px-3 py-2 rounded-lg">
            <label class="text-sm font-medium text-green-900">Connect:</label>
            <select 
              bind:value={sourceNodeId}
              class="px-2 py-1 border border-green-200 rounded text-sm bg-white focus:outline-none focus:ring-2 focus:ring-green-500"
            >
              <option value="">Source</option>
              {#each nodeIds as nodeId}
                <option value={nodeId}>{nodeId}</option>
              {/each}
            </select>
            <span class="text-green-700">→</span>
            <select 
              bind:value={targetNodeId}
              class="px-2 py-1 border border-green-200 rounded text-sm bg-white focus:outline-none focus:ring-2 focus:ring-green-500"
            >
              <option value="">Target</option>
              {#each nodeIds as nodeId}
                <option value={nodeId}>{nodeId}</option>
              {/each}
            </select>
            <button 
              on:click={addEdgeManually}
              class="px-3 py-1 bg-green-600 text-white rounded text-sm hover:bg-green-700 focus:outline-none focus:ring-2 focus:ring-green-500"
            >
              Add Edge
            </button>
          </div>
    
          <!-- Action Buttons -->
          <div class="flex items-center gap-2">
            <button 
              on:click={deleteSelected}
              class="px-3 py-2 bg-red-600 text-white rounded text-sm hover:bg-red-700 focus:outline-none focus:ring-2 focus:ring-red-500 disabled:opacity-50 disabled:cursor-not-allowed"
              disabled={selectedElements.length === 0}
            >
              Delete Selected ({selectedElements.length})
            </button>
            
            <button 
              on:click={saveFlow}
              class="px-3 py-2 bg-purple-600 text-white rounded text-sm hover:bg-purple-700 focus:outline-none focus:ring-2 focus:ring-purple-500"
            >
              Save Flow
            </button>
    
            <button 
              on:click={clearFlow}
              class="px-3 py-2 bg-gray-600 text-white rounded text-sm hover:bg-gray-700 focus:outline-none focus:ring-2 focus:ring-gray-500"
            >
              Clear All
            </button>
          </div>
    
          <!-- Load Section -->
          <div class="flex items-center gap-2 bg-yellow-50 px-3 py-2 rounded-lg">
            <input 
              bind:value={jsonInput}
              placeholder="Paste JSON here..."
              class="px-2 py-1 border border-yellow-200 rounded text-sm bg-white focus:outline-none focus:ring-2 focus:ring-yellow-500 w-48"
            />
            <button 
              on:click={loadFlow}
              class="px-3 py-1 bg-yellow-600 text-white rounded text-sm hover:bg-yellow-700 focus:outline-none focus:ring-2 focus:ring-yellow-500"
            >
              Load Flow
            </button>
          </div>
        </div>
    
        <!-- Stats -->
        <div class="mt-2 text-sm text-gray-600">
          Nodes: {nodes.length} | Edges: {edges.length} | Selected: {selectedElements.length}
          {#if hasSubtypes && selectedSubtype}
            | Current: {selectedNodeType} - {selectedSubtype.split('-').map(word => word.charAt(0).toUpperCase() + word.slice(1)).join(' ')}
          {:else}
            | Current: {selectedNodeType}
          {/if}
        </div>
      </div>
    
      <!-- Flow Canvas -->
      <div class=" mt-2 flex-1 rounded-xl border border-gray-200">
        <SvelteFlow
          bind:nodes
          bind:edges
          {nodeTypes}
          onconnect={onConnect}
          onnodeclick={handleNodeClick}
          onedgeclick={handleEdgeClick}
          onpaneclick={handlePaneClick}
          fitView
          attributionPosition="bottom-left"
          class="bg-white"
        >
          <Controls position="top-right" />
          <Background 
          bgColor="#e5e7eb"
          patternColor="#9CA3AF"
          variant={BackgroundVariant.Cross} gap={20} size={1} />
        </SvelteFlow>
      </div>
    </div>
    
    <!-- Save Modal -->
    {#if showSaveModal}
      <div class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white p-6 rounded-lg shadow-xl max-w-2xl w-full mx-4 max-h-96">
          <div class="flex justify-between items-center mb-4">
            <h3 class="text-lg font-semibold">Flow JSON</h3>
            <button 
              on:click={() => showSaveModal = false}
              class="text-gray-500 hover:text-gray-700 text-xl"
            >
              ×
            </button>
          </div>
          
          <textarea 
            bind:value={savedJson}
            readonly
            class="w-full h-64 p-3 border border-gray-300 rounded font-mono text-sm bg-gray-50 resize-none focus:outline-none"
          ></textarea>
          
          <div class="flex justify-end gap-2 mt-4">
            <button 
              on:click={copyToClipboard}
              class="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              Copy to Clipboard
            </button>
            <button 
              on:click={() => showSaveModal = false}
              class="px-4 py-2 bg-gray-600 text-white rounded hover:bg-gray-700 focus:outline-none focus:ring-2 focus:ring-gray-500"
            >
              Close
            </button>
          </div>
        </div>
      </div>
    {/if}