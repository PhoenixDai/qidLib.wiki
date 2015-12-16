**Configure JRE 7**  
`tar -xvf jdk-7*`  
`sudo mkdir /usr/lib/jvm`  
`sudo mv ./jdk1.7* /usr/lib/jvm/jdk1.7.0`  
`sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk1.7.0/bin/java" 1`  
`sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk1.7.0/bin/javac" 1`  
`sudo update-alternatives --install "/usr/bin/javaws" "javaws" "/usr/lib/jvm/jdk1.7.0/bin/javaws" 1`  
`sudo chmod a+x /usr/bin/java`  
`sudo chmod a+x /usr/bin/javac`  
`sudo chmod a+x /usr/bin/javaws`  

`sudo update-alternatives --config java`  

**Configure JRE 8**  
`tar -xvf jdk-8*`  
`sudo mkdir /usr/lib/jvm`  
`sudo mv ./jdk1.8* /usr/lib/jvm/jdk1.8.0`  
`sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk1.8.0/bin/java" 1`  
`sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk1.8.0/bin/javac" 1`  
`sudo update-alternatives --install "/usr/bin/javaws" "javaws" "/usr/lib/jvm/jdk1.8.0/bin/javaws" 1`  
`sudo chmod a+x /usr/bin/java`  
`sudo chmod a+x /usr/bin/javac`  
`sudo chmod a+x /usr/bin/javaws`  

`sudo update-alternatives --config java`
