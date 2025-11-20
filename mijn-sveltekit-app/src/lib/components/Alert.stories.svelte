<script module>
    import { defineMeta } from '@storybook/addon-svelte-csf';
    import Alert from '$lib/components/Alert.svelte';
    import Button from '$lib/components/button/Button.svelte';
  
    const { Story } = defineMeta({
      title: 'UI/Alert',
      component: Alert,
      tags: ['autodocs'], // Docs-tab automatisch
    });
  </script>
  
  <Story name="Alert met tekst" asChild>
    <Alert>
      Let op! Dit is een alert
    </Alert>
  </Story>
  
  <Story name="Alert + Button" asChild>
    <Alert>
      Let op! Klik op de button:
      <Button label="Klik hier" color="red" />
    </Alert>
  </Story>
  
  
<!-- Waarom dit duidelijk is
Tekst children: alles wat je tussen <Story> en </Story> zet, wordt door Alert gebruikt als slot.
Component children: je kunt componenten zoals Button er direct tussen zetten.
asChild gebruiken: Storybook rendert het Alert-component exact zoals jij schrijft. Zonder asChild probeert Storybook automatisch <Alert> te renderen, wat soms niet werkt als je zelf children toevoegt.
Dus als je dit bestand opent later, denk je:
“Ah, kinderen zet ik gewoon tussen <Story>-tags, en asChild gebruik ik als ik volledige controle wil over het renderen.” -->