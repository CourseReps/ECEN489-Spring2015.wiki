# Serialization in JAVA ##
----
Java provides a mechanism called object serialization to represent an object as a sequence of bytes that includes the object's data as well as information about the object's type and types of data stored in object.

After a serialized object has been saved to a file or sent through a socket to other machines, it can be read from the file or socket bound to the incoming port and deserialized. Deserialization means that the type information and bytes that represent the object and its data can be used to recreate the object in memory. 

*Note:* The entire process is JVM independent, meaning an object can be serialized on one platform and can be deserialized on an entirely different platform.

### Classes and Methods for Serialization/Deserialization: ###

The methods for serializing and deserializing an object is contained in classes **ObjectInputStream** and ObjectOutputStream**.






