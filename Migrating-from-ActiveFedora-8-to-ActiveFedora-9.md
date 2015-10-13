NR = No Replacement

AF8 `ActiveFedora::Base` methods not deprecated

    #internal_uri (use #uri)?
    .connection_for_pid

AF8 `ActiveFedora::Datastream` methods that do not exist in AF9 `ActiveFedora::File`

    #dsid -> (?)
    #dsSize -> #size
    #external? (NR)
    #mimeType -> #mime_type
    #pid (NR)

AF8 `ActiveFedora::Datastreams` methods not present in AF9 `ActiveFedora::FilesHash`

    #include? -> #key? (or #has_key?)
