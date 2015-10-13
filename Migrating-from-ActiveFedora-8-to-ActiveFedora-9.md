**NR** = No Replacement; **F3** = Fedora 3; **F4** = Fedora 4; **AF8/9** = ActiveFedora 8/9

### `ActiveFedora::Base` 

Methods

    #internal_uri 
    .connection_for_pid (NR)

### `ActiveFedora::Datastream`

Now `ActiveFedora::File`

Methods

    #dsid (NR, a File has an #id, but it's not the equivalent of an F3 datastream id)
    #dsSize -> #size
    #external? (NR)
    #mimeType -> #mime_type
    #pid

Notes

- `#pid` exists as a deprecated version of `#id`, but is not the id of the "parent" resource as it is for an F3 datastream (#pid returns the PID of the digital object of which the F3 datastream is a part.)

### `ActiveFedora::Datastreams`

Now `ActiveFedora::FilesHash`

Methods

    #include? -> #key? (or #has_key?)
