![Screenshot (641)](https://github.com/KaranSrivastava13/CompressandDecompress/assets/124868305/e3b3b0d7-7473-491b-8a79-3642278eabfc)

 Explanations-

1. Main.java - 

This class serves as the entry point of the application and sets up the GUI.

* The main method is the starting point of the application.
* It uses SwingUtilities.invokeLater() to ensure that GUI-related operations are executed on the Event Dispatch Thread (EDT).
* Inside the run() method of SwingUtilities.invokeLater(), a new instance of CompressionApp (a custom JFrame subclass) is created and made visible.

2. CompressionApp.java -

This class represents the main application frame, which allows users to compress and decompress files.

* CompressionApp extends JFrame to create the main application window.
* It contains buttons for both compression and decompression.
* The actionPerformed() method handles button clicks and performs the appropriate action (compress or decompress).
* The FileSelector object is used to handle file selection.

3. Compressor.java

This class handles the compression of a file using the GZIP algorithm.

* The compress method takes the input file path and output file path as parameters.
* It uses FileInputStream to read data from the input file and FileOutputStream to write compressed data to the output file.
* A GZIPOutputStream is used to perform GZIP compression.
* Data is read from the input file in chunks and written to the compressed output file.
* Streams are properly closed after compression is complete.

4. Decompressor.java

This class handles the decompression of a GZIP-compressed file.

* The decompress method takes the input file path and output file path as parameters.
* It uses FileInputStream to read compressed data from the input file and FileOutputStream to write decompressed data to the output file.
* A GZIPInputStream is used to perform GZIP decompression.
* Compressed data is read in chunks and written to the decompressed output file.
* Streams are properly closed after decompression is complete.

5. FileSelector.java

This class provides methods to select input and output files using a file chooser dialog.

* The getSelectedFilePath method opens a file chooser dialog to select an input file. It returns the selected file's absolute path or null if canceled.
* The getOutputFilePath method opens a file chooser dialog to select an output file location with a default name. It returns the selected location's absolute path or null if canceled.


Together, these classes form an application that allows users to compress and decompress files using the GZIP algorithm, with the convenience of file selection through file chooser dialogs.