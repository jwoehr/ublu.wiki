# 2017-09-25 NetBeans properties changed
JTopen 9.4 was released today.

I worked very hard to build it, rather that simply downloading the release, as I feel I should keep as centered as possible in the whole chain of open source which makes up Ublu.

I have changed the Netbeans project properties. This will only affect you if you modify and build Ublu yourself under NetBeans.

The change is that the `nbproject/project.properties` file points to the sources and docs for JTOpen in

* `/usr/local/src/JTOpen/dist6/src.zip`
* `/usr/local/src/JTOpen/dist/doc.zip`

This is easier for connecting Ublu to building JTOpen.