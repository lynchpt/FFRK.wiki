## REST Service - Concepts ##

### Hierarchy ###

As mentioned in the README page, the Enlir data is completely tabular because it resides on a spreadsheet. My goal for the FFRK Api was to add value to this Enlir resource by making explicit the hierarchical relations that are implicit in Enlir and returning data in a nested hierarchical form.

Enlir implies certain relationships by having shared keys in different sheets. An example is how the Character Sheet has a column called name with values like "Tyro", "Luneth" etc. If you look at the Character column in the Relics sheet, you'll see values of "Tyro" and "Luneth" among others - using exactly the same names in both sheets. This lets the api establish a parent-child or containment relationship such that Character data can contain Relic data for that Character. This pattern of implied key relationships in Enlir being expressed as containment in the api is repeated throughout the Enlir spreadsheet and thus the api; fortunately Enlir is very diligent about using the exact same string to represent the same concept across different sheets.

To keep payload sizes down for the api (although they are still rather high), the api enforces an important rule about containment relationships: containment relationships only extend downward from parent to child, and never upward. To continue with our concrete example above: Character objects (as returned by the json payload) contain a set of Relic objects, but Relic objects do **not** contain an object referring to the Character that contains it. All upward references are done using integer ids. So, a Relic object has a CharacterId property that you can use to look up the Character that contains it. This pattern is used for all relationships in the api. We will discuss these ids more below. 

### Pivoting ###

### Generated Ids ###

### IdLists ###

### TypeLists###