Sometimes it is enough to fill in a persons name for the "creator" assertion, but in this case we want to store more information about person who created the object than just their name.  So now we'll make the creator point to a node that is a FOAF Person class.

```ruby

class DublinCoreAsset
  include ActiveFedora::RdfObject 
  map_predicates do |map|
    map.title(in: RDF::DC)
    map.creator(in: RDF::DC, class_name: 'Person')
    map.contributor(in: RDF::DC, class_name: 'Person')
    #...
  end

  class Person
    include ActiveFedora::RdfObject
    map_predicates do |map|
      map.name(in: RDF::FOAF)
      map.email(in: RDF::FOAF, to: 'mbox') 
    end
  end
end
```

Now let's add a creator with a name and an email:

```ruby
graph = RDF::Graph.new
=> #<RDF::Graph:0x3fe8298e01c4(default)>
subject = RDF::URI('http://example.com/1234')
=> #<RDF::URI:0x3fe82995c01c URI:http://example.com/1234>
asset = DublinCoreAsset.new(graph, subject)
=> #<DublinCoreAsset:0x007fd0532c9658 @graph=#<RDF::Graph:0x3fe8298e01c4(default)>, @rdf_subject=#<RDF::URI:0x3fe82995c01c URI:http://example.com/1234>>
>> asset.title="A picture of a waterfall"
=> "A picture of a waterfall"
>> asset.creator.build(name: "Ansel Adams", email: "aa@anseladams.com")
=> #<DublinCoreAsset::Person:0x007fabc19a1978 @graph=#<RDF::Graph:0x3fe8298e01c4(default)>, @rdf_subject=#<RDF::Node:0x3fd5e0ca5cec(_:g70187831942380)>, @new_record=true>
>> asset.creator
=> [#<DublinCoreAsset::Person:0x007fabc19a1978 @graph=#<RDF::Graph:0x3fe8298e01c4(default)>, @rdf_subject=#<RDF::Node:0x3fd5e0ca5cec(_:g70187831942380)>, @new_record=true>]
>> asset.creator.first.email
=> ["aa@anseladams.com"]
>> puts asset.graph.dump(:ntriples)
<http://example.com/1234> <http://purl.org/dc/terms/title> "A picture of a waterfall" .
<http://example.com/1234> <http://purl.org/dc/terms/creator> _:g70187831942380 .
_:g70187831942380 <http://xmlns.com/foaf/0.1/name> "Ansel Adams" .
_:g70187831942380 <http://xmlns.com/foaf/0.1/mbox> "aa@anseladams.com" .
```

As you see, the Person instance is represented by the B-node (blank node) identified with the id `_:g70187831942380`




