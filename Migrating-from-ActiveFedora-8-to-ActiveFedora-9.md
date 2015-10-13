**NR** = No Replacement

### `ActiveFedora::Base` 

    #internal_uri (use #uri)?
    .connection_for_pid

### `ActiveFedora::Datastream`

Now `ActiveFedora::File`

Methods

    #dsid -> (?)
    #dsSize -> #size
    #external? (NR)
    #mimeType -> #mime_type

Notes

    #pid exists but is not the id of the "parent" resource as in a sense it is for an AF datastream (#pid returns the PID of the digital object of which the datastream is a part.)

### `ActiveFedora::Datastreams`

Now `ActiveFedora::FilesHash`

Methods

    #include? -> #key? (or #has_key?)
