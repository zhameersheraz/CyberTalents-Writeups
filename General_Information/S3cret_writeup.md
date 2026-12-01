# S3cret — CyberTalents Writeup

**Challenge:** S3cret  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 3226  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** rm ~/s3cret  

---

## Description

*"I need to remove a file called s3cret in my home directory. which command should i use"*

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| Action | Remove a file |
| Location | The file is in the home directory |

### Step 2: Understanding the Linux Command

In Linux, two things need to be combined to answer this correctly:

- 🗑️ The command to **remove a file** in Linux is `rm` (remove)
- 🏠 The **home directory** is represented by `~` in Linux — it is a shortcut for `/home/username` or `/root` for the root user
So to remove a file called `s3cret` from the home directory:

![Terminal session showing the solve](assets/S3cret/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ rm ~/s3cret    
     
```

Breaking it down:

| Part | Meaning |
|---|---|
| rm | Remove command — deletes a file |
| ~/s3cret | ~ = home directory, s3cret = the file name |

⚠️ **Note:** `rm` permanently deletes the file — there is no trash/recycle bin in Linux. Use with caution!

### Step 3: Format the Answer

The full command to remove the file from the home directory:

```bash
     
rm ~/s3cret    
     
```

## Key Takeaways

This is a **Linux Basics** challenge. Two key concepts are tested here — knowing the `rm` command to delete files, and knowing that `~` represents the home directory in Linux. These are fundamental Linux skills that every cybersecurity professional must know. Remember: `rm` is permanent — unlike Windows, Linux has no recycle bin by default.

## Flag

```bash
     
rm ~/s3cret    
     
```
