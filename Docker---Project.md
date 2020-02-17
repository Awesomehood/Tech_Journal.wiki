* docker has to be installed on machine

* First make a directory for redmine

* `mkdir redmine` although mine somehow became ~/redmine so watch out

* `cd redmine`

* create and then configure the stack.yml file

* vim stack.yml

* my file [stack.yml ](https://github.com/Awesomehood/Tech_Journal/blob/master/stackyml)

* open up the fire wall

* `sudo ufw allow 8080/tcp`

* go to the redmine directory and compose the stack.yml file

* `docker-compose -f stack.yml up`

* then go to a browser and go to http://docker01-william:8080 

* You've successfully set it all up! 