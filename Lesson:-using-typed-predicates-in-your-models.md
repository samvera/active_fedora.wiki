Sometimes it is enough to fill in a string containing a date for the created_date, but in this case, let's say we want to actually works with date objects. We can declare the type of a field by giving the field a block that asserts the type is `:date`:


```ruby

class DublinCoreAsset
  include ActiveFedora::RdfObject 
  map_predicates do |map|
    map.title(in: RDF::DC)
    map.created(in: RDF::DC) do |f|
      f.type :date
    end
    #...
  end
end
```

Now let's add a created date:

```ruby
graph = RDF::Graph.new
=> #<RDF::Graph:0x3fe8298e01c4(default)>
subject = RDF::URI('http://example.com/1234')
=> #<RDF::URI:0x3fe82995c01c URI:http://example.com/1234>
asset = DublinCoreAsset.new(graph, subject)
=> #<DublinCoreAsset:0x007fd0532c9658 @graph=#<RDF::Graph:0x3fe8298e01c4(default)>, @rdf_subject=#<RDF::URI:0x3fe82995c01c URI:http://example.com/1234>>
>> asset.created = Date.parse('1952-02-23')
=> Sat, 23 Feb 1952
>> asset.created.first.class
=> Date
>> puts asset.graph.dump(:ntriples)
<http://example.com/1234> <http://purl.org/dc/terms/created> "1952-02-23Z"^^<http://www.w3.org/2001/XMLSchema#date> .
```

As you see, the created attribute is stored as a date, and not a string literal.  

# Next Step
Go on to [[Lesson%3A-Define-a-Complex-Network-of-Related-RDF-Types]] or return to the [[Tame your RDF Metadata with ActiveFedora]] landing page.