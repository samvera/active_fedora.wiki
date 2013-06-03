This lesson is known to work with active-fedora version 6.1.1.   
_Please update this wiki to reflect any other versions that have been tested._

# Goals
* 

# Explanation
The next few lessons will show ways to work with complex networks of related RDF Types.  You may need these features in order to work with RDF content like MADS metadata, which specifies deep trees of linked data structures, or you may need it to work with your own custom networks of linked content.  

These features are designed to follow the pattern established by the _nested attributes_ behaviors in Rails (aka. ActiveRedord/ActiveModel) In order to align with existing tutorials and documentation on the Rails nested attributes behaviors, we will create RDF Types representing `Member`, `Question`, and `Answer` nodes.  

### Members

`Member` nodes will represent people/users who have nicknames, givenName and familyName. That information will be expressed using FOAF.  Members also have any number of `Question` nodes.  We will use the Fedora Relationships Ontology to express the relationship between Members and Questions.

### Questions

`Question` nodes have dc:title, dc:abstract, and any number of `Answer` nodes.  We will use a custom Vocabulary and custom predicate to represent the relationship between Questions and Answers.

### Answers

`Answer` nodes just have an rdf:value


# Steps

## Step: Define the Member RDF Type and a Custom Vocabulary

Create a file called `member.rb` with this content:
```ruby
require "active-fedora"
require "questions_vocab"
class Member
  include ActiveFedora::RdfObject
  map_predicates do |map|
    map.nick(in: RDF::FOAF)
    map.givenName(in: RDF::FOAF)
    map.familyName(in: RDF::FOAF)
    map.questions(to: "askedQuestion", in: QuestionsVocab)
  end
end
```

Also create a file called `questions_vocab.rb` with this content:
```ruby
class QuestionsVocab < Vocabulary("http://example.com/ontologies/QuestionsAndAnswers/0.1/")
  property :askedQuestion
  property :hasAnswer
end
```

This much is repeating things that were covered in previous lessons.

In the console, create a Member object and add a couple questions to it.

The resulting graph contains Questions as Literals.  We want them to be Question nodes that conform to a specific RDF Type that we've defined.  In order to enable that, we need to create the class for that `Question` RDF Type and specify in our `Member` class that its `:questions` predicate should point to `Question` nodes.

## Step: Define the Question RDF Type and Set up Association from Members to Questions

Define the `Question` class as an RDF Type

```ruby
require "active-fedora"
require "questions_vocab"
class Question
  include ActiveFedora::RdfObject
  map_predicates do |map|
    map.title(in: RDF::DC)
    map.abstract(in: RDF::DC)
    map.answers(to: "hasAnswer", in: QuestionsVocab)
  end
end
```

Then update the `Member` class to make its `question` predicate point to `Questionq nodes.

in member.rb, update the line with `map.questions` to look like this:
```ruby
map.questions(to: "askedQuestion", in: QuestionsVocab, class_name: Question)
```


## Step: Define the Answer RDF Type



# Next Step
Go on to [[Lesson]] or return to the [[Tame your RDF Metadata with ActiveFedora]] landing page.