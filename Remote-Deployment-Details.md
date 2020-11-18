During this sprint we moved the front-end and back-end to remote EC2 server operating within a Kubernetes cluster. The front-end is located at 

http://a05ca03ed94f848dfa2d6ef975d395ff-284278107.us-east-1.elb.amazonaws.com/revoverflow/

Additionally you'll see in remotes that the initial keyword is doubled. Example:

`const response = await authAxios.post<Question>(/question/question, question);`

`const response = await authAxios.get<any>(/question/question?&size=${size}&page=${page});`

and this is because of how Kubernetes works in handling the mapping to the controllers
