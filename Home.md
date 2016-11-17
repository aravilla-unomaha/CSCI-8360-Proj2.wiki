Welcome to the CSCI-8360-Proj2 wiki!

**Steps to Execute the project:**

1. Before running the place all the files in one directory which also has two directories Dataset and Queryset directories which hold data collections.
2. The first program to be executed is the preprocess.java and next Queries.java. These should be only during the initial execution. Subsequent executions can exclude this step. 
3. To retrieve the documents execute the hash.java file.

**Files Description:**

**preprocess.java**

This program divides the entire collection of data which was given in one file to different files and stores them in Dataset directory after removing stop words and special characters.

**Queries.java**

This programs functions same as preprocess.java but is carried on query data and stores them in Queryset directory.

**hash.java**

This program should executed to retrieve the documents. This program performs function calls to all other program files to create necessary Hashmaps.

**index.java**

index.java creates Hashmap containing inverted index.

**IDF.java**

IDF.java creates Hashmap containing IDF values. 

**TF.java**

TF.java creates Hashmap containing TF values.

**Qhash.java**

Qhash.java evaluates each query by creating Hashmap for each one and caluclating similar documents from data provided by Qset.java, Qtf.java and simmeasure.java programs.

**Qset.java**

Qset.java calculates a set containing unique File names in which atleast one term of the query appeared.

**Qtf.java**

Qtf.java creates a Hashmap containing tf values of query terms.

**simmeasure.java**

simmeasure.java calculates similarity values of files in the set using wieghts of terms with respect to data collection and query collection.