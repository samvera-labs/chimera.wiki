<pre>
# does not include setting up ruby and rails
mkdir ~/github/chimera
cd ~/github
git clone https://github.com/samvera-labs/chimera.git
cd ~/github/chimera
git remote add upstream https://github.com/mlibrary/chimera.git
bundle install --without production --path .bundle
bundle exec rake db:migrate
# test
bundle exec rake ci

# start fedora in seperate shell
cd ~/github/chimera && bundle exec fcrepo_wrapper -p 8984
# start solr in seperate shell
cd ~/github/chimera && bundle exec solr_wrapper -d solr/config/ --collection_name hydra-development
# start redis in seperate shell
cd ~/github/chimera && redis-server
# start rails server in seperate shell
cd ~/github/chimera && bundle exec rails server

# install
bundle exec rake hyrax:default_admin_set:create

# if already installed once, hyrax:default_admin_set:create will fail with message to clean fedora
# bundle exec rails console
# require 'active_fedora/cleaner'
# ActiveFedora::Cleaner.clean!

bundle exec rake hyrax:default_collection_types:create

# if necessary, add your email address as admin in config/role_map.yml and restart rails server
# localhost:3000/data
# add an account under your email address
# create the collection "DataSet Admin Set" of type Admin Set and assign
#   one-step mediated deposit workflow, also need to set the 
#  "allow all depositors to deposit" setting on permissions.
# Go to Dashboard, settings, features, and disable batch upload
</pre>