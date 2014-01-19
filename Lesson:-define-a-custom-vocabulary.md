A custom vocabulary is simply a namespace and a set of terms.  We encode these into a Ruby class so they are useable by the RDF.rb gem.

We'll start out by defining a vocabulary about images.  We'll give it the namespace "http://projecthdyra.org/images#".  We'll give it three terms: "height", "width", and "color_depth".

```ruby
class ImageVocabulary < RDF::Vocabulary("http://projecthdyra.org/images#")
  property :height
  property :width
  property :color_depth
end
```

Now you can see that each of these properties resolves to a URI:

```ruby
ImageVocabulary.height
=> #<RDF::URI:0x3fe828f1dee8 URI:http://projecthdyra.org/images#height>
```

