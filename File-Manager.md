File manager contains saving and loading functions for saving with fe. filewriter, binary. Depending on the function, every exception will be logged to console.

### Functions:
* GetCustomFolderPath(Environment.SpecialFolder type) - returns a special system folder.
* TrimPathEnd(string path, int amount) - trims path by a specified number of folders from the end.
* TrimPathStart(string path, int amount) - trims path by a specified number of folders from the start.
* DirectoryExists(string path) - returns true, if directory exists.
* FileExists(string path) - returns true, if file exists.
* SaveFileBinary(string path, object data) - saves data in binary.
* TrySaveFileBinary(string path, object data) - returns true if it was able to save data in binary.
* LoadFileBinary(string path) - loads data in binary.
* TryLoadFileBinary(string path, out object data) - returns true if it was able to load data in binary.
* SaveFileJSON(string path, object data, bool preattyPrint) - Saves data in JSON. If preattyPrint is set to true, saving will be easier to read by the user (read values directly from the file using notepad), but the file will be bigger.
* TrySaveFileJSON(string path, object data, bool preattyPrint) - returns true if it was able to save data in JSON. If preattyPrint is set to true, saving will be easier to read by the user (read values directly from the file using notepad), but the file will be bigger.
* LoadFileJSON(string path) - Loads data in JSON.
* TryLoadFileJSON(string path, out object data) - returns true if it was able to load data in JSON.
* DeleteFile(string path) - deletes specified file.
* DeleteFolder(string path) - deletes specified folder with every item inside it.
* DeleteDirectory(string path) - deletes specified directory using simple Directory.Delete().
* CreateDirectory(string path) - creates specified directory.
* SaveFileWriter(string path, string data) - saves data using FileWriter.
* TrySaveFileWriter(string path, string data) - returns true if it was able to save data using FileWriter.
* LoadFileWriter(string path) - loads data using FileWriter.
* TryLoadFileWriter(string path, out string data) - returns true if it was able to load data using FileWriter.