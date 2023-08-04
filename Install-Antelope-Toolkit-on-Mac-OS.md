### Installation on Mac OS X

1. Clone DUNES repo

- Grab the latest tag from here https://github.com/AntelopeIO/DUNES/tags
- Download the zip from the latest tag to install 
- Note: Don't clone the main branch since that may not work - the tagged releases work

2. Add DUNES repo to path
- As per [Antelope Install Instructions](https://github.com/AntelopeIO/DUNES/blob/main/README.md) - this installs the "dune" command line tool
3. Run Docker 
4. Docker Settings
- Go to Docker settings, Make sure file sharing is enabled on '/' (root folder)
- [Optional] Assign more cores for faster builds under Settings -> Resources

5. Mac System Settings
- Go to Privacy and Security -> Full Disk Access, enable for Docker and Terminal

6. Run dune
```
dune --version
```

- This installs the docker image and proves dune is installed with the version output

7. In Docker, inspect the file system on the dune container - Click through /host/Users/your_user/... path to your build directory - if you get security warnings and errors, go to back to system settings and make sure full disk access is enabled.
8. Run build - dune -- (command) runs commands direct on the dune container, or open a terminal window on Docker Desktop on the container, type 'bash', then do the builds directly from there.

### Make with Ninja
1. - configure cmake and ninja
cmake -S . -B ./build -G Ninja

2. - on docker container add ninja

apt-get update
apt-get install ninja-build

3. - run ninja by typing 'ninja'

### Wasm opt to reduce the binary size

