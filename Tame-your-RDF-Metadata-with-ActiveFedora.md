# Tame your RDF Metadata with ActiveFedora

This Tutorial is known to work with ActiveFedora version 6.0.0.   
_Please update this wiki to reflect any other versions that have been tested._

## Notes
**Disclaimer**:  This is not an introductory RDF primer, nor is it an introduction to the rdf.rb gem.  It assumes that you know how to read RDF and understand how to manipulate RDF graphs with the rdf.rb gem.  If you are comfortable with both Ruby and RDF (even if you haven't looked at rdf.rb), you will probably be comfortable with this tutorial, but might want to reference the rdf.rb API docs when it comes to understanding how graph operations are performed underneath the hood.

**Note**: When we show examples of RDF graphs, we mainly use n-triples

**Note**: All of the code used in this tutorial is currently part of the active-fedora gem and the modules are namespaced within the ActiveFedora namespace (ie. ActiveFedora::RdfNode).  This is because the code was all written by & for people using Fedora.  However, internally, these modules do not have any dependencies on active-fedora or Fedora.  If you want to use the functionality outside of active-fedora, **we would not be opposed to someone splitting it out into a separate gem similar to om** (possibly call it om-rdf) and fix the namespaces to suit.  In fact, if you speak up requesting it, one of the existing maintainers might do it.

## Goals

* Define Ruby Classes for Creating, Parsing and Manipulating RDF Metadata
* Declare & Use your own Vocabularies of RDF predicates alongside the default Vocabularies provided by rdf.rb
* Define Ruby Classes that Create, Parse and Manipulate heterogeneous graphs of linked RDF Nodes
* Use your Ruby Classes to Parse and edit existing RDF documents
* Put your RDF into Fedora Datastreams and Retrieve it from Fedora Datastreams

## Lessons (ActiveFedora 7)
1. [[Install ActiveFedora]]
1. [[Lesson: Use RDF to represent flat metadata like Dublin Core (AF7)]]
1. [[Lesson: Define a custom Vocabulary (AF7)]]
1. [[Lesson: Define a Complex Network of Related RDF Types (AF7)]]
1. [[Lesson: Using Rails Nested Attributes behavior to modify Nested Nodes (AF7)]]
1. [[Lesson: Use Rails fields_for helper to Create Forms that Edit Complex Nested RDF Graphs (AF7)]]
1. [[Lesson: Write your RDF into Fedora Datastreams (AF7)]]
1. [[Lesson: Control Indexing of your RDF metadata (AF7)]]
1. [[Lesson: Using typed predicates in your models (AF7)]]

## Lessons (ActiveFedora 6)

1. [[Install ActiveFedora]]
1. [[Lesson: Use RDF to represent flat metadata like Dublin Core]]
1. [[Lesson: Define a custom Vocabulary]]
1. [[Lesson: Define a Complex Network of Related RDF Types]]
1. [[Lesson: Using Rails Nested Attributes behavior to modify Nested Nodes]]
1. [[Lesson: Use Rails fields_for helper to Create Forms that Edit Complex Nested RDF Graphs]]
1. [[Lesson: Write your RDF into Fedora Datastreams]]
1. [[Lesson: Control Indexing of your RDF metadata]]
1. [[Lesson: Using typed predicates in your models]]

Unfinished Lessons:

1. [[Lesson: Using RDF lists]]
1. [[Lesson: Parse an Existing RDF File with a Terminology]]

## Next Steps

If you're using Hydra, return to the [Dive into Hydra](https://github.com/projecthydra/hydra-head/wiki/Dive-into-Hydra) tutorial.  
If you're using XML Metadata, check out the [Tame your XML with OM](https://github.com/projecthydra/om/wiki/Tame-your-XML-with-OM) tutorial.  