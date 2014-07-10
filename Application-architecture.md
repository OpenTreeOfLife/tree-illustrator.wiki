### Questions

This will be a web app - but users will generally go to a particular site (e.g. on opentreeoflife.org) to use a “canonical” instance?

Will the web app require a framework with local server functionality (e.g. web2py, tangelo), or will it be pure client JS?

For dealing with very large trees, we need a server API and reference implementation(s) - phylografter and treemachine

### Existing Arbor Components for possible adaption/reuse

**Tangelo** is the rapid web app development framework the Arbor team is developing as part of our development effort.  This framework uses Javascript technology for interactive rendering and couples it with the processing power of embedded python algorithms for connectivity to analyses, remote web services, and scalable server-side computing.

https://github.com/Kitware/tangelo

http://tangelo.readthedocs.org/en/v0.6.1/

**Romanesco** is the technology we are developing to embed analysis algorithms into user-facing applications.  Romanesco currently allows algorithms written in either python or R to be wrapped and invoked from client applications, including web-based ones.  Romanesco formalizes a way to dynamically bind data to an an algorithm,  invoke the algorithm, and expose the output results for writing to storage, input to another algorithm, etc. We are using Romanesco to wrap Geiger and other R-based phylogenetics analyses to create interactive applications that embed  non-trivial data processing.  

https://github.com/arborworkflows/romanesco

http://romanesco.readthedocs.org/en/latest/

**girder** provides web-based authentication and storage for datasets.  It is an emerging technology aimed at being like a “big data dropbox”.  Datasets stored in girder can be assigned URIs for access by clients through web services.  girder supports data item-based access control.  Objects stored in girder can have access controls assigned to them, so multiple user roles are allowed.  For example, one class of user could create and delete datasets, another class of user could have read-only access to some or all datasets.    We feel this technology will be helpful for public-facing web pages or production systems where multiple users will have different levels of access or sensitive datasets need to be hosted without allowing anonymous access. 

https://github.com/girder/girder

http://girder.readthedocs.org/en/latest/

**Combined app** - The following is the code for the app which combines all three pieces. It is currently the arborweb subdirectory of the ArborWebApps repository, but will soon get it's own space:

https://github.com/arborworkflows/ArborWebApps/tree/master/arborweb

I don’t recommend trying to download and get the combined app running.  It is very intricate.  We are close to having an automatically building VM instance.  

All pieces of this software are licensed with Apache v2 or similar permissive license.
