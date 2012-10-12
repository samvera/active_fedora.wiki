Share your working ActiveFedora Models here.  Please add categories as necessary.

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

[Video](https://github.com/projecthydra/active_fedora/wiki/Video-Models) | [Image](https://github.com/projecthydra/active_fedora/wiki/Image-Models) | [Generic File](https://github.com/projecthydra/active_fedora/wiki/GenericFile-Models) | Policy Object | Book | Item | Set | Collection | Workflow Object | ETD | Journal Article Preprint

From dor-services at Stanford:
You can see many examples of models used for our digital object workflow at https://github.com/sul-dlss/dor-services/tree/master/lib/dor/models. ActiveFedora models include [Item](https://github.com/sul-dlss/dor-services/blob/master/lib/dor/models/item.rb), [Set](https://github.com/sul-dlss/dor-services/blob/master/lib/dor/models/set.rb), and [Collection](https://github.com/sul-dlss/dor-services/blob/master/lib/dor/models/collection.rb), and other model behaviors are mixed in via Describable, Embargoable, etc.
* Admin Policy Object (APO): [model](https://github.com/sul-dlss/dor-services/blob/master/lib/dor/models/admin_policy_object.rb) [fixture](https://github.com/sul-dlss/dor-services/blob/master/spec/fixtures/apo_druid_fg890hi1234.xml)
* Item: [model](https://github.com/sul-dlss/dor-services/blob/master/lib/dor/models/item.rb) [fixture](https://github.com/sul-dlss/dor-services/blob/master/spec/fixtures/item_druid_ab123cd4567.xml)
* Set: [model](https://github.com/sul-dlss/dor-services/blob/master/lib/dor/models/set.rb)
* Collection: [model](https://github.com/sul-dlss/dor-services/blob/master/lib/dor/models/collection.rb)
* Workflow object: [model](https://github.com/sul-dlss/dor-services/blob/master/lib/dor/models/workflow_object.rb)

From Hydrus at Stanford: You can see model definitions at https://github.com/sul-dlss/hydrus/tree/master/app/models/hydrus. Notice that many of these are extensions of the models declared in dor-services, e.g., [the APO model](https://github.com/sul-dlss/hydrus/blob/master/app/models/hydrus/admin_policy_object.rb) extends the dor-services APO model.