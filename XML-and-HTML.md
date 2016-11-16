## XML

Quest uses XML to arrange data in your game. If you go to _Tools - Code view_ you can see the XML code that is your game. Here is the code for a blank game:
```
<asl version="550">
  <include ref="English.aslx"/>
  <include ref="Core.aslx"/>
  <game name="blank">
    <gameid>35ccfb71-ef3a-4edc-aba6-7c556231626b</gameid>
    <version>1.0</version>
    <firstpublished>2016</firstpublished>
  </game>
  <object name="room">
    <inherit name="editor_room" />
    <object name="player">
      <inherit name="editor_object" />
      <inherit name="editor_player" />
    </object>
  </object>
</asl>
```
Generally you have no need to look at the full code view, but just occasionally it is useful, for example if you are creating or editing a library, or when [spell checking](https://github.com/ThePix/quest/wiki/Spell-Checking), and some idea of XML is useful.

### Basic XML

A chunk of XML - called an element - typically consists of a start tag, possible with attributes, the content, and the end tag. Tags are delineated by angle brackets, with a slash before the name in the end tag:
```
<tag name="value">The content</tag>
```
Elements can nest, but they cannot overlap, so this is allowed because the `inner` element is entirely nested inside the `outer` element:
```
<outer name="value">The content <inner>Some inner content</inner></outer>
```
This is not, because the two elements overlap:
```
<left name="value">The content <right>Some inner content</left></right>
```
If an element has no content, a reduced form can be used:
```
<tag name="value"/>
```
Valid XML should include a link at the start to a document type definition, and this will state exactly what elements are allowed where, and with what attributes. Quest has no such link, but it still has a set of rules.

### XML and Quest

The outer most element of a Quest document is the `asl` element; everything goes inside there. Inside that are the various parts of a Quest game: include (references to libraries), game, verb, command, object, function, turnscript, walkthrough. Every game has one game object, but can have any number of the other objects. All the attributes (in Quest terms) are elements inside those elements, except the `name` attribute, which is a XML attribute.

Looking again at the blank game, you can see the `game` object has a name attribute as an XML attribute, but `gameid`, `version` and `firstpublished` are all XML elements.
```
  <game name="blank">
    <gameid>35ccfb71-ef3a-4edc-aba6-7c556231626b</gameid>
    <version>1.0</version>
    <firstpublished>2016</firstpublished>
  </game>
```
By default elements that hold Quest attributes are strings, but the type attribute can state otherwise. Here is some XML that defines an integer attribute called "temp" and a string dictionary called "statusattributes", and gives the latter a single name-value pair.
```
        <temp type="int">0</temp>
        <statusattributes type="stringdictionary">
          <item>
            <key>temp</key>
            <value>Temperure: !°C</value>
          </item>
```

## HTML

### Basics

HTML is the mark-up language used on web pages to control how a browser will display the page.

Like XML, HTML is derived from SGML, a markup language developed 30 years ago, and uses the same scheme of tags. There are differences, but recent versions of HTML have become more XML like, and the differences are not worth discussing here. If you follow the rules for XML when writing HTML you will a step ahead of the game.