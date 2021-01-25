Here is a list of parameters you can add to URL in order to set generator options and control its behavior on load. It can be used to share exactly the same generated coat of arms (COA) without need to send the image.

* `coa` - string representing COA. It will provide exactly the same COA unless incompatible major change for the tool is deployed or you are using custom tinctures or charge. Use it like `azgaar.github.io/Armoria/?coa={"t1":"or", "charges":[{"charge":"mascle","t":"vert","p":"jlh","size":0.7}]}`. To get a correct link, just click on `Share` button at the Navigation pane.

* `seed` - COA seed. Use like `azgaar.github.io/Armoria/?seed=123` replacing `123` with COA seed. Seed will provide the same COA till the next tool update, so if you need to save it permanently, use a different method.

* `view` - if set to `1` and `coa` or `seed` is provided, Armoria will open in view-only mode, without UI rendered. Use it like `https://azgaar.github.io/Armoria/?view=1&size=400&coa={"t1":"or", "charges":[{"charge":"mascle","t":"vert","p":"jlh","size":0.7}]}`. View-only mode is designed for embedding COA into other sites, consider using the code below:

````
<embed
  type="image/svg+xml"
  src="https://azgaar.github.io/Armoria/?view=1&size=400&coa={"t1":"or", "charges":[{"charge":"mascle","t":"vert","p":"jlh","size":0.7}]}"
  width="200"
  height="200">
````

* `size` - COA size for view-only mode, see above.