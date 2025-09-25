<script lang="ts">
 import * as Sidebar from "$lib/components/ui/sidebar/index.js";
</script>
 
<Sidebar.Root
  variant="floating"
  collapsible="offcanvas" 
  side="left"                
  class="z-50 bg-background shadow-lg"
  style="--sidebar-width:16rem; --sidebar-width-mobile:16rem;"
>
  <Sidebar.Header>
    <!-- isi header jika ada -->
  </Sidebar.Header>
  <Sidebar.Content>
    <Sidebar.Group>
      <!-- menu dsb -->
    </Sidebar.Group>
  </Sidebar.Content>
  <Sidebar.Footer>
    <!-- footer jika ada -->
  </Sidebar.Footer>
</Sidebar.Root>