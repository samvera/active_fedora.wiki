NR = No Replacement

AF8 `ActiveFedora::Base` methods not deprecated

    #internal_uri (use #uri)?
    .connection_for_pid

AF8 `ActiveFedora::Datastream` methods that do not exist in AF9 `ActiveFedora::File`

    #dsid -> (?)
    #dsSize -> #size
    #external? (NR)
    #mimeType -> #mime_type

    Notes

    #pid exists but is not the id of the "parent" resource as in a sense it is for an AF datastream (#pid returns the PID of the digital object of which the datastream is a part.)

AF8 `ActiveFedora::Datastreams` methods not present in AF9 `ActiveFedora::FilesHash`

    #include? -> #key? (or #has_key?)
