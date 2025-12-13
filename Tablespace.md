## 1. Create a tablespace sha_tb01?
### Ans : 
 
<img width="940" height="114" alt="image" src="https://github.com/user-attachments/assets/aa89abcc-8d13-490f-8860-6937993ecdf8" />


## 2. Create a datafile named as shadb01.dbf in ‘/opt/stage/shadb01.dbf’ with size 2GB?
### Ans : To create this datafile, the tablespace must be present in that location.
### Let’s first move to “opt” location.
 
<img width="940" height="230" alt="image" src="https://github.com/user-attachments/assets/2428293d-e4ea-4cf1-b7a6-a843a67ee179" />

### On checking, there is no “stage” file exist.
### So, first we need to create this but from “root” user.

 
<img width="644" height="83" alt="image" src="https://github.com/user-attachments/assets/699a664c-1a54-4fcf-b67e-2dbd281a12c7" />

### Now, we are in “root” user.
### Let’s create “stage” directory.
 
<img width="923" height="194" alt="image" src="https://github.com/user-attachments/assets/5674c8d4-f935-477b-a6e6-f2296bbef38b" />

### Now, to create datafile, the tablespace must be present.
### For that, we need to change the ownership from “root” to “oracle”
 
<img width="940" height="174" alt="image" src="https://github.com/user-attachments/assets/18cd6226-733c-4c2c-ab0c-5b6841fedfb1" />


### Now, we need to create the Tablespace, which will create datafile automatically.
 
<img width="940" height="100" alt="image" src="https://github.com/user-attachments/assets/b66033ee-a05f-4369-8ff9-21a12df44655" />


## 3. How to resize datafile shadb01 to 4G?
### Ans : 
 
<img width="884" height="165" alt="image" src="https://github.com/user-attachments/assets/847dbd19-179f-4dea-97b4-7783dd92ce36" />


## 4. How to check list of datafiles and tablespaces in database?
### Ans : To views these information, we have two views i.e “v$” view and “dba” view.

### Here we are using “dba” view to check list of datafiles.
### For Datafile, we need to use “dba_data_files”
 
<img width="940" height="224" alt="image" src="https://github.com/user-attachments/assets/58ad9002-33b6-40de-84dd-e42de80b9bc6" />


### For Tablespace, we need to use “dba_tablespaces”
 
<img width="923" height="450" alt="image" src="https://github.com/user-attachments/assets/f4fdcf64-d593-4e12-b82b-aa4e31255604" />


## 5. Command to check tablespace utilization (%free, %used)?
### Ans : For this, we can use another view where we can get these details i.e
### “dba_tablespace_usage_metrics”
 
<img width="808" height="440" alt="image" src="https://github.com/user-attachments/assets/a8581733-7d1e-4474-81d5-c7605de8a293" />


## 6. How will you check the number of datafile and its size which belongs to specific tablespace?
### Ans : There are basically 2 questions.
### First let us check for the total number of datafile.
 
<img width="595" height="226" alt="image" src="https://github.com/user-attachments/assets/e32e2f14-c95c-49f1-a325-511968f9e411" />


### Now, let us check datafile size for each tablespace
 
<img width="940" height="406" alt="image" src="https://github.com/user-attachments/assets/f64dc0a5-83cf-4aea-a658-ed8281f73f58" />


## 7. How to Drop non default datafile?
### Ans : When trying to drop this datafile, it gives error
 
<img width="940" height="151" alt="image" src="https://github.com/user-attachments/assets/ae477359-0e6c-4830-bd8d-665410b369a3" />


### To fix this, we need to make it “offline” and then we will able to Drop.
 
<img width="940" height="123" alt="image" src="https://github.com/user-attachments/assets/4926a3a8-b3d3-45db-b649-4410cc08e13a" />

<img width="940" height="122" alt="image" src="https://github.com/user-attachments/assets/87750473-de9f-490f-96b0-d256a5b1a78e" />

 
### To verify,
 
<img width="940" height="262" alt="image" src="https://github.com/user-attachments/assets/597016fd-6870-4e35-be15-70845f19fae5" />


# TEMP TABLESPACE:
## 1. Create temp datafile sha_tmp with 200M size?
### Ans : 
 
<img width="940" height="170" alt="image" src="https://github.com/user-attachments/assets/2d6d5363-57d1-4bae-9e5e-62fcde030fdb" />


## 2. Check number of temp datafiles with size?
### Ans :  For temp datafiles, we use “dba_temp_files” view
 
<img width="940" height="242" alt="image" src="https://github.com/user-attachments/assets/23bb4d98-9b5c-4fd6-bdd8-9ddbd46fc364" />


## 3. Command to check temp tablespace Utilization (%free, %used)?
### Ans :  For this, we can use another view where we can get these details i.e
### “dba_temp_free_space”
 
<img width="940" height="323" alt="image" src="https://github.com/user-attachments/assets/b5834449-91f0-4852-aeba-33d1205ff327" />


## 4. How to Drop temp (Default) datafile?
### Ans : 

# UNDO TABLESPACE:
## 1. How to add undo datafile with size 1GB?
### Ans : Let’s create “undotbs03.dbf’ undo datafile.
 
<img width="940" height="117" alt="image" src="https://github.com/user-attachments/assets/c0c4bf86-656b-4a37-a91e-57c063b2e94e" />


## 2. How to check undo retention parameter at Database level?
### Ans : At Database level, we have two ways.
### Using ‘show parameter’,
 
<img width="850" height="190" alt="image" src="https://github.com/user-attachments/assets/f09191d3-87a2-40f9-a51f-7a0b12c6de7c" />


### Using ‘v$parameter’,
 
<img width="756" height="203" alt="image" src="https://github.com/user-attachments/assets/4d9e1b45-0f9b-433b-9b0b-61acf223fd6a" />


## 3. How to increase undo retention policy for 1 day?
### Ans : We can increase the retention policy for 1 day.
### 1 day = 24 x 60 x 60 = 86400 seconds
 
<img width="751" height="95" alt="image" src="https://github.com/user-attachments/assets/6fe2de33-451b-4323-930a-7b7c5137b5d0" />


### To verify,
 
<img width="753" height="191" alt="image" src="https://github.com/user-attachments/assets/a94daaea-b46b-47b0-a643-5f06f7bc9d29" />


## 4. Commands to check undo tablespace utilization?
### Ans : 

<img width="1032" height="198" alt="image" src="https://github.com/user-attachments/assets/47ee9299-00a2-4ecd-bcce-b7d378adc77f" />

<img width="1162" height="152" alt="image" src="https://github.com/user-attachments/assets/bf46fe39-b77c-40f7-8edb-4f879cc1f418" />

## 5. How to Drop undo datafile?
### Ans : When trying to drop this datafile, it gives error
 
<img width="896" height="203" alt="image" src="https://github.com/user-attachments/assets/aaf94326-38ea-4e81-9b7a-7753b4c4e89f" />

### On checking, this UNDOTBS3 is orphaned tablespace.
### To check
 
<img width="940" height="428" alt="image" src="https://github.com/user-attachments/assets/f35cd07b-9290-4963-be44-811db110fff4" />

### To fix this, 
 
<img width="940" height="96" alt="image" src="https://github.com/user-attachments/assets/dcb4b87d-fef1-471f-9d63-173282767386" />

<img width="885" height="108" alt="image" src="https://github.com/user-attachments/assets/c65452ae-1f8b-4ce6-99f3-1bdaebf6cbde" />

 

### Tablespace is now dropped.
### To verify,

<img width="940" height="124" alt="image" src="https://github.com/user-attachments/assets/ba6bddf2-c480-48e6-9f1e-7b3e057b8d6b" />
