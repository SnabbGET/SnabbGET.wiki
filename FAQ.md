# How to use SnabbGET?

## On Windows

For the moment, Windows support is not tested. Please use WSL, try to compile in the Linux section or
[contribute](https://github.com/SnabbGET/SnabbGET/pulls).

## On Linux

1. First, download or clone this repository.
2. Open a bash session
3. If you haven't compiled the libraries (first use), type:
   
   ```sh
   make libs
   ```
   
   It should compile the libraries (Readline).
4. Compile SnabbGET:
   
   ```sh
   make # [DEBUG=off]
   ```
   
5. Then, execute SnabbGET:
   
   ```
   ./output
   ```

*TODO: Add screenshots*
