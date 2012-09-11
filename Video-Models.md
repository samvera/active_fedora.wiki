Back to [Sample Models](https://github.com/projecthydra/active_fedora/wiki/Models-in-the-Wild) page.

## Archival Video (Rock Hall)
[Model](https://github.com/awead/Hydra-Rock/blob/master/app/models/archival_video.rb) | [Test](https://github.com/awead/Hydra-Rock/blob/master/spec/models/archival_video_spec.rb) | [Fixtures](https://github.com/awead/Hydra-Rock/tree/master/spec/fixtures/fedora)

### Description

This model is used to track archival video content.  Actual video files can be associated via the isPartOf relationship ...

### Notes

All of the rockhall_pbcore_document fixtures are Archival Videos 
In order to use these objects, you will also need the ExternalVideo model from this project.