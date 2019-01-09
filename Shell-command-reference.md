Directory manipulation

ls = list all content
	Modified by -a; all content
	-l long form of content
		Contains access rights
		Number of hard links (child directories)
		Username of file owner
		Name of group that owns file
		File size in bytes
		Date and time of file creation
		File name
	-t sort by time
=======
Introductory note! If you ever are confused about how to use a command, just type the command, followed by -h or --help

 - ls = list all content
	 - Modified by -a; all content
	 - -l long form of content
		 - Contains access rights
		 - Number of hard links (child directories)
		 - Username of file owner
		 - Name of group that owns file
		 - File size in bytes
		 - Date and time of file creation
		 - File name
	 - -t sort by time

pwd = print working directory

 - cd = change directory
	 - .. Goes up a directory
	 - ../.. Goes up 2 directories and so on
	 - ~ goes to home directory
 - mkdir = make directory
 - touch = make a file (specify file name at end)
 - cp = copy
	 - 1st file, copy from
	 - 2nd file, copy to
	 - Can overwrite files with this
	 - Can copy multiple files from different directories to a single directory
	 - *; Can copy all files in a directory to a new location
	 - *a; copies all files starting with letter 'a' to a new directory
 - mv = move
	 - Works like cp
	 - Can rename files with this
	 - Old_name new_name
 - rm = remove a file
	 - Need to preface with -r to remove directories
 - file = view what type of file a file is

Redirection

 - echo = displays something on screen
	 - ".." a string of stuff
	 - ".." >, moves string to a file
 - cat = displays contents of a file
	 - 'file' > 'file1' moves content of file to file1
	 - 'file' >> 'file1' adds content of file to file1
	 - < 'file' takes content from file and uses command to the left on it
	 - | = "pipe", uses left command output as input for command on right
 - wc = displays numbers of lines, words, and characters in a file
 - sort = sorts the content of a specified file in alphabetical order
	 - Can use pipe to do further commands with sorted output
 - uniq = displays unique values in a file
 - grep = global regular expression print
	 - Recognizes a string and returns values in a file that contain the string
	- -i = makes grep case insensitive

 - history = display all previous bash commands
	 write history to a file

git = command to use git

Link for more github commands: https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html
