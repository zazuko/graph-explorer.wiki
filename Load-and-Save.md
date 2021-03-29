Ontodia has an API for storing and loading a diagram. Since Ontodia builds diagrams over existing graph data, the library 
 honors this data and when a diagram is stored only geometry of diagram is persisted, namely: positions of elements, links. Each time the diagram is loaded the actual data (classes, labels, properties) is retrieved from underlying data source to ensure that only the latest data is being displayed.

Diagram layout data is an object that is safely serializable to JSON.

## Using the API ## 

Please see examples and usage at [src/examples/demo.ts](https://github.com/ontodia-org/ontodia/blob/master/src/examples/demo.ts)

### Saving the diagram ###

You can store a diagram by providing onSaveDiagram handler to Workspace properties. It's called when the user clicks "Save Diagram" button. You can access current diagram geometry with `workspace.getModel().exportLayout()`.

```ts
const props: WorkspaceProps & ClassAttributes<Workspace> = {
    ref: onWorkspaceMounted,
    onSaveDiagram: workspace => {
        const {layoutData} = workspace.getModel().exportLayout();
        window.location.hash = saveLayoutToLocalStorage(layoutData);
        window.location.reload();
    },
};
```

### Loading the diagram ###

A diagram can be loaded by passing stored layout when initializing the diagram. There is validateLinks option that will force Ontodia to check whether all the links are alive before displaying it to the user.

```js
const layoutData = ...;
model.importLayout({
    layoutData,
    dataProvider: new DemoDataProvider(),
    validateLinks: true
});
```
