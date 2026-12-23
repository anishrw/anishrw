[← All projects](https://github.com/anishrw/anishrw#project-directory)

# Unix shell · CS 439

My teammate and I built a C shell that runs commands interactively or from a batch file.

## Parsing and execution

We split command lines into arguments and handled built-ins such as cd, path and exit in the shell process. For external commands, we searched the configured path and started the program in a child process.

## Parallel commands and redirection

We supported launching multiple commands from one line and redirecting output to a file. The key distinction was which changes should persist in the shell and which belong only to the child process.

Class restrictions require me to keep the source code private. If you’d like to see a project, contact me at [anish.nishr@gmail.com](mailto:anish.nishr@gmail.com) or [linkedin.com/in/anishroy123](https://www.linkedin.com/in/anishroy123/) for a walkthrough of what I can share.
