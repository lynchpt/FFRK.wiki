## REST Service - Concepts ##

### Hierarchy / Containment ###

The Enlir data that is the underlying data for the api is completely tabular because it resides on a spreadsheet. My goal for the FFRK Api was to add value to this Enlir resource by making explicit the hierarchical relations that are implicit in Enlir and returning data in a nested hierarchical form.

Enlir implies certain relationships by having shared keys in different sheets. An example is how the Character Sheet has a column called name with values like "Tyro", "Luneth" etc. If you look at the Character column in the Relics sheet, you'll see values of "Tyro" and "Luneth" among others - using exactly the same names in both sheets. This lets the api establish a parent-child or containment relationship such that Character data can contain Relic data for that Character. This pattern of implied key relationships in Enlir being expressed as hierarchical containment in the api is repeated throughout the Enlir spreadsheet and thus the api; fortunately Enlir is very diligent about using the exact same string to represent the same concept across different sheets.

To keep payload sizes down for the api (although they are still rather high), the api enforces an important rule about containment relationships: containment relationships only extend downward from parent to child, and never upward. To continue with our concrete example above: Character objects (as returned by the json payload) contain a set of Relic objects, but Relic objects do **not** contain an object referring to the Character that contains it. All upward references are done using integer ids. So, a Relic object has a CharacterId property that you can use to look up the Character that contains it. This pattern is used for all relationships in the api. We will discuss these ids more below. 

### Pivoting ###

Another limitation imposed on the data in the Enlir spreadsheet is that once the key for a row is decided (for example, Name on the Character sheet), related data that is more naturally expressed by a sub collection of row (like Character stats for each of levels 50, 65, 80, and 99) must nonetheless be spread out each into individual columns. In our Character stats example, there are 36 columns devoted to showing 9 stat types (HP, ATK, DEF, etc) across the four different aforementioned Level values.

When processing Enlir data for this api, I take advantage of the freedom of using a non tabular payload to **pivot ** certain types of data into more compact collections of property objects that the parent can contain. To continue our stats example, in this case the api exposes Character stats as follows:

``` csharp
public class Character
{
  // other stuff
  //
  public IEnumerable<StatsByLevelInfo> StatsByLevelInfos { get; set; }
}

//there are four of these child objects in each Character (one each for Level 50, 65, 80, 99)
public class StatsByLevelInfo  
{
    public int Level { get; set; }

    public string IntroducingEvent { get; set; }
    public int IntroducingEventId { get; set; } //filled in during merge phase

    public int HitPoints { get; set; }
    public int Attack { get; set; }
    public int Defense { get; set; }
    public int Magic { get; set; }
    public int Resistance { get; set; }
    public int Mind { get; set; }
    public int Accuracy { get; set; }
    public int Evasion { get; set; }
    public int Speed { get; set; }
}
```

This pattern is repeated for many other types of data. The Character object itself contains pivoted collections of SchoolAccessInfo, and EquipmentAccessInfo, the Dungeon object has pivoted collections of reward information and so on.

### Generated Ids ###

### IdLists ###

### TypeLists###