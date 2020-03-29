The basic tutorial video on the Ghidra website shows how to import a simple Windows binary into Ghidra for analysis and that is fine for the Windows game.dat or WorldBuilder.exe files. However if you try and import a macOS universal binary you will find that its actually an archive of two or more binaries and requires more steps to import these binaries correctly. Importing data exported by other users is also slightly more complicated

#### Importing macOS Universal Binaries

1. Import the universal macOS binary as directed by the basic Ghidra tutorial. When you do it will prompt you that it has detected nested file within the binary and ask you what kind of import to do.

[[https://user-images.githubusercontent.com/2813117/77766254-4c124780-7037-11ea-89f5-4eb0f99b2c12.png|alt=Container%20Detected]]

2. Select Batch to bring up the batch importer to import both types of binary. The x86 binary will likely be the primary binary you reference, but the PowerPC binary is useful for getting an alternative opinion on the decompilation of the code and for showing where byte swapping was done to support the big endian architecture.

[[https://user-images.githubusercontent.com/2813117/77766620-cf339d80-7037-11ea-84ed-b1513d9697cc.png|alt=Batch%20Import]]

3. Assuming you are happy to import both binaries, click OK. You may also want to select the option to strip any container paths.

4. The import will proceed on the binaries you selected and you will be taken back to the project window. You can then proceed on either of the binaries as though you had just imported one.

Note that it is also possible to import them one at a time using the "Filesystem" option instead of "Batch" which is not covered here.

#### Importing Data From Other users

Coming soon.
