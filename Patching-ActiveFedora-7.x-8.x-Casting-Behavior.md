Background: https://groups.google.com/d/msg/hydra-tech/t4K3rdFIfhg/p0SNT15DnvwJ

ActiveFedora 7.x/8.x permits loading any repository object into any model, regardless of the model assertions persisted for that object (via hasModel in RELS-EXT).

For example, if you have an object asserting the `Collection` module with PID `test:1`, you can retrieve that object via the `.find` method on another model class:

```ruby
> Item.find("test:1")
# => returns an Item instance, not a Collection instance.
```

The main part of the patch is to override `ActiveFedora::ContentModel.best_model_for(obj)`.  In ActiveFedora 7.x/8.x, when the object's class is *not* a known model for the object (as asserted in the repository) *and* it's not `ActiveFedora::Base`, *then* it simply returns the object's class -- i.e., the "best model" is not a "known model" in this case, which is why the `.find` example above works as it does.  So, here we patch `best_model_for` to return only a matching class or subclass for the class of the object:

```ruby
ActiveFedora::ContentModel.module_eval do
  # Returns the first known model for the object is equal to or a                                               
  # subclass of the object's class.                                                                             
  # This bubbles up, e.g., to prevent mis-casting via `.find`.                                                  
  def self.best_model_for(obj)
    known_models_for(obj).find { |model| model <= obj.class }
  end
end
```

Note that we have eliminated logic that might be needed in cases that use model class hierarchies.  We are assuming that we do not need to find the most specific class model known, and that the first is sufficient.