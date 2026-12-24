# Linux-File-Permissions
Hands-on Linux file permissions lab for SOC analyst practice
# Linux File Permissions – SOC Analyst Lab

## Objective

Practice Linux file system navigation, file extraction,
and file permission management using the command line.

## Environment

- Kali Linux
- Linux Terminal

## Steps Performed

1. I downloaded an AI-generated SOC lab ZIP file.

2. I opened the terminal and used `pwd` to see my current working directory.

3. I used `ls` to see the files and directories in my current location.

4. I used `cd Downloads` to navigate to the Downloads directory.

5. I noticed that the file was compressed, so I used `unzip` to extract it.

6. After extracting the file, I found a directory named SOC_Lab.

7. I used `cd SOC_Lab` to navigate into the directory.

8. I used `ls -la` to check all the files, directories, and their permissions.

9. I selected the last file, START.txt, and used `ls -l START.txt` to check its individual permissions.

## Initial Findings

-rw------- 1 mark mark 2422 Dec 23 18:37 START.txt

- File Type: Regular file
- Owner: mark
- Group: mark
- Hard Links: 1
- File Size: 2,422 bytes
- Permissions: 600

I noticed that only the owner had read and write permissions.
The group and other users had no permissions.

## Permission Management

### Step 1 – Group Permissions

I gave the group read and write permissions using the following command:

chmod g+rw START.txt

I then verified the changes using:

ls -l START.txt

Result:

-rw-rw---- (660)

### Step 2 – Other Users' Permissions

I gave other users read and write permissions using the following command:

chmod o+rw START.txt

I then verified the changes using:

ls -l START.txt

Result:

-rw-rw-rw- (666)

## Final Results

- Owner: Read and Write
- Group: Read and Write
- Others: Read and Write
- Execute Permissions: None

## Security Considerations

I performed this exercise in a controlled lab environment
to understand how Linux file permissions work.

I understand that giving all users write permissions
can create security risks. In a real-world environment,
I would follow the principle of least privilege and
give users only the permissions they need.

## Skills Demonstrated

- Linux Command Line
- File System Navigation
- File Extraction
- File Permission Management
- Access Control
- Permission Verification
- Principle of Least Privilege
- Security Awareness
