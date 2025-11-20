<script module>
  // Importeer defineMeta van de Svelte CSF-addon voor Storybook v3
  import { defineMeta } from '@storybook/addon-svelte-csf';
  
  // Importeer je component dat je wilt tonen in Storybook
  import Button from './Button.svelte';
  
  // Importeer een helper voor acties (event logging) in Storybook
  import { fn } from 'storybook/test';

  // Defineer metadata voor de stories van deze component
  const { Story } = defineMeta({
    title: 'UI/Button', // Naam in Storybook-navigatie
    component: Button,  // Het component dat getoond wordt
    tags: ['autodocs'], // Zet automatische Docs-tab aan
    argTypes: {         // Definieer welke props (args) kunnen worden aangepast in Controls
      label: { 
        control: 'text',            // Tekstveld in Controls
        description: 'Tekst op de button' // Beschrijving in Docs-tab
      },
      color: { 
        control: { type: 'select' }, // Dropdown in Controls
        options: ['red', 'blue', 'green'], // Keuze-opties
        description: 'Achtergrondkleur van de button' // Beschrijving in Docs-tab
      },
      onClick: { 
        action: 'clicked',           // Logt klikken in de Actions-tab
        description: 'Klik-event handler' // Beschrijving in Docs-tab
      }
    },
    args: {                         // Default waarden voor alle stories
      label: 'Klik',
      color: 'blue',
      onClick: fn()                 // Standaard klikactie
    }
  });
</script>

<!-- Default variant van de Button -->
<Story name="Default" args={{ label: 'Klik', color: 'blue' }} />

<!-- Red variant van de Button -->
<Story name="Red" args={{ label: 'Stop', color: 'red' }} />

<!-- Green variant van de Button -->
<Story name="Green" args={{ label: 'Go', color: 'green' }} />


