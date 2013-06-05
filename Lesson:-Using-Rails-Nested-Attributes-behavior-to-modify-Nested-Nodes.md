This lesson is known to work with active-fedora version 6.1.1.   
_Please update this wiki to reflect any other versions that have been tested._

# Goals

# Explanation
Rails has a particular pattern for updating objects across associations.  For example, if I have a web form for editing a Member object and the form allows me to create/update Questions and Answers belonging to that Member, I can update the Member and any/all of its Questions and Answers with a single Hash (ie. a single set of POST parameters).   In Rails, this is called "nested attributes" behavior.  If you read the existing documentation for nested attributes in ActiveRecord, you will find that our RDF Nodes behave in similar ways.

# Steps

## Step: Set up the RDF Types

Follow the steps in [[Lesson: Define a Complex Network of Related RDF Types]] to set up the Member, Question and Answer types.

## Step: Add Nested Attributes behaviors to your Classes

In order to use nested attributes behaviors, we need to tell our classes to support it.  This requires one line in each of the classes that will support it.

In member.rb add `accepts_nested_attributes_for :questions` and in question.rb add `accepts_nested_attributes_for :answers`

Example `member.rb`:

```ruby
require "active-fedora"
require "./vocabularies/questions_vocab"
require  "./question.rb"
class Member
  include ActiveFedora::RdfObject
  rdf_type "http://xmlns.com/foaf/0.1/Person"
  map_predicates do |map|
    map.nick(in: RDF::FOAF)
    map.givenName(in: RDF::FOAF)
    map.familyName(in: RDF::FOAF)
    map.questions(to: "askedQuestion", in: QuestionsVocab, class_name: "Question")
  end
  accepts_nested_attributes_for :questions
end
```

Example `question.rb`:

```ruby
require "active-fedora"
require "./vocabularies/questions_vocab"
require  "./answer.rb"
class Question
  include ActiveFedora::RdfObject
  rdf_type QuestionsVocab.Question
  map_predicates do |map|
    map.title(in: RDF::DC)
    map.description(in: RDF::DC)
    map.answers(to: "hasAnswer", in: QuestionsVocab, class_name: "Answer")
  end
  accepts_nested_attributes_for :answers
end
```

## Step: Build a Graph from a Hash using `.attributes=`

Here's the Hash that we will use to create a Member with one Question that has 2 answers.  
```ruby
{
  member: {
    nick: "thenick",
    givenName: "Julius",
    familyName: "Caesar",
    questions_attributes: {
      title: "Where are we?",
      description: "I have no idea how we got here.",
      answers_attributes: [
        {description: "Don't sweat it. I don't know either."},
        {description: "The answer is 42."}
      ]
    }
  }
}
```
In the previous step, we told Member nodes to accept nested attributes for questions and told Question nodes to accept nested attributes for answers.  Because we set that up, now when we put `question_attributes` into the Hash of attributes for updating a Member or put `answers_attributes` in the Hash of attributes for updating a Question the info will be used to build/update Question and Answer nodes.

In the console, pass the 

```
require "./member.rb"
member = Member.new(RDF::Graph.new)
params = {
  member: {
    nick: "thenick",
    givenName: "Julius",
    familyName: "Caesar",
    questions_attributes: {
      title: "Where are we?",
      description: "I have no idea how we got here.",
      answers_attributes: [
        {description: "Don't sweat it. I don't know either."},
        {description: "The answer is 42."}
      ]
    }
  }
}
member.attributes = params[:member]
member.graph.dump(:ntriples)
```

## Step: Build multiple nodes in a graph by passing an Array of Hashes into `.attributes=`

In the previous step, the value of `questions_attributes` was a Hash and `answers_attributes` was an Array.  This highlights the fact that you can either pass attributes to a _single_ associated node by using a single Hash in one of your `_attributes` keys, or you can pass attributes to _multiple_ associated nodes by using an Array of Hashes in one of the `_attributes` keys.


# Next Step
Go on to [[Lesson]] or return to the [[Tame your RDF Metadata with ActiveFedora]] landing page.