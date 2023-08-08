## Colors

Consider using [ColorBrewer](https://colorbrewer2.org/) to select print-friendly and color-blind-safe colors for your graphics.

How to pick the least wrong colors: https://matthewstrom.com/writing/how-to-pick-the-least-wrong-colors/



## Molecules:

* RMG: https://rmg.mit.edu/molecule_search

* SMILES Drawer: https://smilesdrawer.surge.sh/playground.html
  
  How to remove the image background:
   * Save the `html` script bellow ## locally (similar versions can also be found under `use` in the website)
   * Open the file in any editing software (Notepad++, VScode etc.)
   * Change the SMILES according to your structure in `sd.draw()`
   * Save and open the `html` file in a web browser, the image presented will be saved without a background
   * If you change the SMILES again in the file, refresh your web browser version to get the updated image

```
<!DOCTYPE html>
<html>

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
</head>

<body>
    <img id="imgExample" data-smiles-options="{ 'width': 400, 'height': 400 }" />

    <div style="background-color: #000">
        <svg id="svgExample" />
    </div>
    <script type="text/javascript" src="https://unpkg.com/smiles-drawer@2.0.1/dist/smiles-drawer.min.js"></script>
    <script>
        let moleculeOptions = {};
        let reactionOptions = {};

        let sd = new SmiDrawer(moleculeOptions, reactionOptions);
        sd.draw('C1=CN=CC=C1CC', '#imgExample')
    </script>
</body>

</html>
```




## Plots in Python

Use [Matplotlib](https://matplotlib.org/), a powerful python based plotting tool

See many [examples here](https://matplotlib.org/stable/gallery/index.html).


## Professional Figures in seconds

Use [Biorender](https://app.biorender.com/portal/technion) to create professional figures and/or posters.
You can get a free account via Technion.

Beautiful and easy data visualization and storytelling: https://flourish.studio/

Make an appealing short video in seconds: https://lumen5.com