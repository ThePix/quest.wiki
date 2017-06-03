This is a quick way to generate a basic map. You still have to type the name and description for each location, but you can do that for a load of rooms in one file, rather than flicking between different dialogues. Whether you think that is useful, is up to you.

The text must go in a file called "quest.yml", and formatted in a specific way (called YAML). Here is an example:

```yaml
- Name: Market Square
  Desc: The market square is a large open area, currently devoid of any market.
  
- Name: Alchemy Shop
  Desc: This is a quaint shop, with a frankly bizarre smell. Herbs are hanging from the beams, the walls are all lined with shelves, and each shelf is cramped with bottles, in a variety of shapes and sizes. There is a small counter, behind which a elderly looking lady, with pointed ears, is watching you intendly. {once:'So you're interested in my herbs and potions?' she asks.
  South: Market Square
```

This is for two rooms. In YAML, each entry in a list starts with a -. Each entry has a set of attributes: "Name", a "Desc" (description), and any number of exits. Each attribute name must start with a calital, and end with a colon. You can put text processor commands in the description, but not at the very start.

Exits are assumed to go both ways. You should only specify one, and it must be to a room high in the list, as seen above, which will give a exit south from the shop to the market square, and another north back again. The name has to match exactly.

Then you need the program to convert it.

```ruby
require 'yaml'

LIST1 = "North;Northeast;East;Southeast;South;Southwest;West;NorthWest;Up;Down;In;Out".split ";"
LIST2 = "South;Southwest;West;NorthWest;North;Northeast;East;Southeast;Down;Up;Out;In".split ";"


class Room
  attr_reader :alias, :desc, :name, :exits

  def initialize name, desc
    @alias = name
    @desc = desc
    @name = name.gsub(' ', '_').gsub(/\'\"\(\)/, '').downcase
    # p @alias
    @exits = []
   end

  def to_s
    s = "  <object name=\"#{@name}\">\n"
    s += "    <inherit name=\"editor_room\" />\n"
    s += "    <alias>#{@alias}</alias>\n"
    s += "    <description><![CDATA["
    s += @desc
    s += "]]></description>\n"
    @exits.each { |exit| s += exit.to_s }
    s += "  </object>\n"
    s
  end

end

class Exit
  attr_reader :to, :dir
  
  def initialize dir, to
    @to = to
    @dir = dir
  end
  
  def to_s
    s = "    <exit alias=\"#{dir.downcase}\" to=\"#{to.name}\">\n"
    s += "      <inherit name=\"#{dir.downcase}direction\" />\n"
    s += "    </exit>\n"
    s
  end

end  



def find list, name
  l = list.select { |e| e.alias == name }
  raise "Not found #{name}" if l.length == 0
  raise "Found multiple #{name}" if l.length > 1
  l[0]
end

def create_exit dir, from, to
  from.exits << Exit.new(dir, to)
  to.exits << Exit.new(reverse(dir), from)
end


def reverse dir
  n = LIST1.index dir
  raise "Direction not found #{dir}" unless n
  LIST2[n]
end    



data = YAML.load_file("quest.yml")
list = []
data.each do |h| 
  # p h
  room = Room.new h['Name'], h['Desc']
  h.delete 'Name'
  h.delete 'Desc'
  # p h
  h.each { |k, v| create_exit k, room, find(list, v) }
  list << room
end



File.open("quest.xml", "w") do |file|
  list.each do |room|
    file << room.to_s
  end
end

print "Done"
```

Put the code in a text file called YamlToQuest.rb, in the same folder as quest.yml. Once you have Ruby installed you can do:

```
ruby YamlToQuest.rb
```

This will produce a file, quest.xml. Open it up, and paste the XML into you game (it needs to go in after this line):

```
  </game>
```
