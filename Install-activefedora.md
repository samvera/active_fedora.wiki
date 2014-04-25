This Tutorial is known to work with ActiveFedora version 6.0.0.  
_Please update this wiki to reflect any other versions that have been tested._

# Goals
* Create a project that has ActiveFedora installed as a dependency

# Steps

### Step 1: Create a new project

To get started, you will create a new folder, set up a Gemfile to install ActiveFedora, and then run bundler.

```text
mkdir af-tutorial
cd af-tutorial
```

### Step 2: Create a Gemfile for the project

Using whichever editor you prefer, create a file (in af-tutorial directory) called Gemfile with the following contents:

```ruby
source 'http://rubygems.org'
gem 'active-fedora'
```

### Step 3: Run bundler

You will need the bundler Gem.  If you don't have it, run `gem install bundler`.

Now run bundler to install the gem:  

```text
bundle install
```

You should now be set to use irb to run the following examples.

# Next Step
If you're doing the **OM XML Tutorial**, proceed to [[Lesson: Define a basic Terminology]]   
If you're doing the **RDF ActiveFedora Tutorial (AF6)**, proceed to [[Lesson: Use RDF to represent flat metadata like Dublin Core]]

If you're doing the **RDF ActiveFedora Tutorial (AF7)**, proceed to [[Lesson: Use RDF to represent flat metadata like Dublin Core (AF7)]]