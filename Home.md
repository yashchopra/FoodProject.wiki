Welcome to the FoodProject wiki!

# Installation Instructions:
-------------------------
1. Install Homebrew 
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)”
2. Install RVM
\curl -L https://get.rvm.io | bash -s stable
3. rvm install ruby-2.3.1
4. gem update —system
5. rvm gemset use global
6. gem install bundler
7. gem install rails
8. mkdir myapp
9. cd FoodProject
10. rvm use ruby-2.3.1@FoodProject --ruby-version --create
11. gem install rails
12. rails new foodproject
13. cd foodproject
14. bundle install

Start the server:
----------------
rails server 
