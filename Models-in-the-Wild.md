Share your working ActiveFedora Models here.

Example of a thoroughly commented Model: https://github.com/projecthydra/active_fedora/blob/master/spec/samples/special_thing.rb

## What to Provide

Model Name
Description
Relevant Use Case(s)

If your code is in a public repository, provide 
* _link_ to the model
* _links_ to any tests for the model
* _links_ to any fixture objects that are instances of the model

If your code is **not** in a public repository, provide a link to _gist_

* copy of the model
* copies of any tests for the model
* copies of any fixture objects that are instances of the model

In both cases, include any code/info about datastreams, OM terminologies, etc.

# Sample Models

## Archival Video (Rock Hall)
[Model](https://github.com/awead/Hydra-Rock/blob/master/app/models/archival_video.rb) | [Test](https://github.com/awead/Hydra-Rock/blob/master/spec/models/archival_video_spec.rb) | [Fixtures](https://github.com/awead/Hydra-Rock/tree/master/spec/fixtures/fedora)

### Description

This model is used to track archival video content.  Actual video files can be associated via the isPartOf relationship ...

### Notes

All of the rockhall_pbcore_document fixtures are Archival Videos 
In order to use these objects, you will also need the ExternalVideo model from this project.


## Digital Image Library (Northwestern University Library)

Model and tests can be found here:

https://gist.github.com/3700575

###Description
The Multiresimage model is used to represent an image object.  The image itself is an external datastream retrieved by using Fedora disseminators to translate requests to our Aware Image Server.  We have an archival version of the image (generally a TIFF file), as well as the display version (JPEG2000).

###Relationships

**belongs_to :admin_policy, :class_name=> "AdminPolicy", :property=>:is_governed_by**

Each object belongs to AdminPolicy object ("is_governed_by"). This helps us enforce authorization to images by having each object 


**has_and_belongs_to_many :collections, :class_name=> "DILCollection", :property=> :is_member_of

Each image can belong to many ("is_member_of") user-generated Collections.  Each user-generated Collection can have many images.


**has_and_belongs_to_many :vraworks, :class_name => "Vrawork", :property => :is_image_of

Each image can belong to ("is_image_of") many VRA work objects.  Each VRA Work object