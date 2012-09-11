Share your working ActiveFedora Models here.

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

## Archival Image (Rock Hall)
[Model](https://github.com/awead/Hydra-Rock/blob/master/app/models/archival_video.rb) | [Test](https://github.com/awead/Hydra-Rock/blob/master/spec/models/archival_video_spec.rb)

Fixtures:
Fixtures Directory: https://github.com/awead/Hydra-Rock/tree/master/spec/fixtures/fedora
All of the rockhall_pbcore_document fixtures are Archival Videos

### Description

This model is used to track archival video content.  Actual video files can be associated via the isPartOf relationship ...

#### Attributes/Fields

(see [delegate_to](https://github.com/awead/Hydra-Rock/blob/master/app/models/archival_video.rb#L22) statements in the code)

#### Datastreams

#### Relationships


### Notes

In order to use these objects, you will also need the ExternalVideo model from this project.

