Some libraries have language support. Some things are easier to make language-neutral than others, so in some cases this will be simple, in others, not so much.

The order to load the library is important, and should look like this (for Danish and ConvLib):

```
<!--Saved by Quest 5.6.5783.24153-->
<asl version="550">
  <include ref="English.aslx" />
  <include ref="Dansk.aslx" />
  <include ref="Core.aslx" />
  <include ref="ConvLib.aslx" />
  <include ref="DanskConvLib.aslx" />
```

ConvLib
-------

A number of dynamic templates:
```
  <dynamictemplate name="NoSpeakTopics">"You wonder what you can talk to " + GetDisplayName(object) + " about..."</dynamictemplate>
  <dynamictemplate name="NoConsultTopics">"You wonder what you can look up with " + GetDisplayName(object) + "."</dynamictemplate>
  <dynamictemplate name="TalkAbout">"Talk to " + GetDisplayName(object) + " about..."</dynamictemplate>
  <dynamictemplate name="ConsultAbout">"Consult " + GetDisplayName(object) + " about..."</dynamictemplate>
  <dynamictemplate name="ConsultableSwitchedOff">CapFirst(object.gender) + " is not switched on."</dynamictemplate>
```
You also need your own version of this verb:
```
  <verb name="consultverb">
    <property>consult</property>
    <pattern>consult</pattern>
    <defaultexpression>"You can't consult " + object.article + "."</defaultexpression>
  </verb>
```
   
ClockLib
--------

This is easy, you just need to set a ciouple of attributes. For example, in your game.start script:

```  
  game_clock.clockmsg = "Looking at your phone, you see it is ###."
  game_clock.waitmsg = "You spend ### minutes waiting, but nothing happens."
```

Note that ### is used as a place holder in both cases.


 
LiftLib
-------

Although the default attributes are in English, you can change them in the editor, so this needs no extra effort.


LiquidLib
---------

Some dynamic templates:
```
  <dynamictemplate name="LiquidAlreadyFull">"It is already full."</dynamictemplate>
  <dynamictemplate name="LiquidAlreadyEmpty">"It is already empty."</dynamictemplate>
  <dynamictemplate name="LiquidNothingHere">"Nothing to fill it with here."</dynamictemplate>
  <dynamictemplate name="LiquidFillFromRoom">"You fill it with " + game.pov.parent.liquidtype + "."</dynamictemplate>
```
This function should be overridden whatever your language to do something useful.
```
  <function name="DrinkLiquid" type="string" parameters="liquidtype">
    msg ("You take a drink from it.")
  </function>
```
These verbs also need to be replaced.
```
  <verb name="fill">
    <property>fill</property>
    <pattern>fill</pattern>
    <defaultexpression>"You can't fill " + object.article + "."</defaultexpression>
  </verb>
  <verb name="empty">
    <property>empty</property>
    <pattern>empty</pattern>
    <defaultexpression>"You can't empty " + object.article + "."</defaultexpression>
  </verb>
  <verb name="drinkfrom">
    <property>drinkfrom</property>
    <pattern>drink from</pattern>
    <defaultexpression>"You can't drink from " + object.article + "."</defaultexpression>
  </verb>
```


NpcLib
------

This one will be a bit of work as there are several small functions that have output, but the output uses two objects, so not suitable for dynamic templates. The NiceDirection function is also best just writing your own version.

```
  <function name="NiceDirection" parameters="exit, addthe" type="string">
    switch (exit.alias) {
      case ("in") { s = "inside" }
      case ("out") { s = "outside" }
      case ("up") { s = "above" }
      case ("down") { s = "below" }
      default {
        if (addthe) {
          s = "the " + exit.alias
        }
        else {
          s = exit.alias
        }
      }
    }
    return (s)
  </function>
  

 <function name="NpcGet" parameters="npc, obj" type="boolean">
    obj.parent = npc
    PrintIfHere (npc.parent, CapFirst(GetDisplayName(npc)) + " picks up the " + GetDisplayAlias(obj) + ".")
    return (true)
  </function>

  <function name="NpcDrop" parameters="npc, obj" type="boolean">
    obj.parent = npc.parent
    PrintIfHere (npc.parent, CapFirst(GetDisplayName(npc)) + " drops the " + GetDisplayAlias(obj) + ".")
    return (true)
  </function>

  <function name="NpcGive" parameters="npc, obj" type="boolean">
    obj.parent = game.pov
    PrintIfHere (npc.parent, CapFirst(GetDisplayName(Member(npc))) + " gives you the " + GetDisplayAlias(obj) + ".")
    return (true)
  </function>

  <function name="NpcLock" parameters="npc, obj" type="boolean">
    if (not obj.locked) {
      obj.locked = true
      PrintIfHere (npc.parent, CapFirst(GetDisplayName(Member(npc))) + " locks the " + GetDisplayAlias(obj) + ".")
    }
    return (true)
  </function>

  <function name="NpcUnlock" parameters="npc, obj" type="boolean">
    if (obj.locked) {
      obj.locked = false
      PrintIfHere (npc.parent, CapFirst(GetDisplayName(Member(npc))) + " unlocks the " + GetDisplayAlias(obj) + ".")
    }
    return (true)
  </function>

  <function name="NpcOpen" parameters="npc, obj" type="boolean">
    if (not obj.isopen) {
      obj.isopen = true
      PrintIfHere (npc.parent, CapFirst(GetDisplayName(Member(npc))) + " opens the " + GetDisplayAlias(obj) + ".")
    }
    return (true)
  </function>

  <function name="NpcClose" parameters="npc, obj" type="boolean">
    if (obj.isopen) {
      obj.isopen = false
      PrintIfHere (npc.parent, CapFirst(GetDisplayName(Member(npc))) + " closes the " + GetDisplayAlias(obj) + ".")
    }
    return (true)
  </function>

  <function name="NpcWear" parameters="npc, obj" type="boolean">
    if (not obj.worn) {
      obj.worn = true
      obj.parent = npc
      PrintIfHere (npc.parent, CapFirst(GetDisplayName(npc)) + " puts on the " + GetDisplayAlias(obj) + ".")
    }
    return (true)
  </function>

  <function name="NpcRemove" parameters="npc, obj" type="boolean">
    if (obj.worn) {
      obj.worn = false
      obj.parent = npc
      PrintIfHere (npc.parent, CapFirst(GetDisplayName(npc)) + " takes off the " + GetDisplayAlias(obj) + ".")
    }
    return (true)
  </function>
```