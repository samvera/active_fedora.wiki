# Bootstrapping and testing (for new AF release managers)

To bootstrap your environment, make sure you clone the right repo: http://github.com/samvera/active_fedora 

To run tests, spin down all other jetty instances (or anything on port 8983), then launch `rake ci` which configures and starts jetty, runs spec tests, and then closes down.  If the that task bombs on you ("unable to connect to Fedora"), you can run each task manually: 

    rake jetty:clean
    rake jetty:start
    rake spec
    rake jetty:stop

# ActiveFedora release management, step by step

1. Ensure submitter of pull request is on the [Samvera's Contributor License Agreement list](https://wiki.lyrasis.org/pages/viewpage.action?pageId=87460368) for ActiveFedora.  If not, ping [Steering](mailto:legal@samvera.org) and request that this be done. (We ultimately want to be sure that all code contributed to Hydra components comes from someone who has signed the CLA.)
1. Merge the pull request via [GitHub](https://github.com/samvera/active_fedora/pulls). (Click the (?) icon for instructions.)
1. Pull that code into your locally cloned repo (and run the usual steps after the pull, e.g., source .rvmrc, bundle install, etc.)
1. Run specs (assuming they pass, continue), or verify specs are passing on the [CI server](https://app.circleci.com/jobs/github/samvera/active_fedora/).
1. Bump version number in [lib/active_fedora/version.rb](https://github.com/samvera/active_fedora/blob/master/lib/active_fedora/version.rb)
1. Modify [release notes](https://github.com/samvera/active_fedora/releases) to include changes in the version (which can usually be culled from commit messages)
1. Commit and push your local changes (just textual, so another round of spec-checking should not be necessary)
1. Build the gem and push it to rubygems.org, tag the release, push the finished tagged release to master: `rake release`
    * If you happen to get an error "rake aborted! There are files that need to be committed first," you may have stuff cluttering up AF's built-in jetty submodule.  If so, do the following: `cd jetty; git checkout .; git clean -df; cd ..; rake release`
    * If this is your first time pushing to rubygems.org, you will be prompted for your rubygem credentials, in which case do the following: `gem push; rake release`
1. Send a release message to [samvera-tech](mailto:samvera-tech@googlegroups.com) and [samvera-releases](mailto:samvera-releases@googlegroups.com) describing the changes (which you can copy from the release notes)

