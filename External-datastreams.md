```ruby
class RemoteAsset < ActiveFedora::Base
  has_metadata :name=>'content', :control_group=>'E', :type=>ActiveFedora::Datastream
end

@asset = RemoteAsset.new
@asset.content.dsLocation = "http://example.com/preserved.jpg"
@asset.save
```

