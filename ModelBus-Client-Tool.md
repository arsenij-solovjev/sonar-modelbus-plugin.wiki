We created a tool for checking in and out files from/to the ModelBus repository. It can be simply called via "make":

    Use
      make checkin URI=http://uri.de/location/in/repository/file.txt FILENAME=location/to/local/file.txt
    to checkin a file located at FILENAME into the repository at a position defined by the URI.

    Use
      make checkout URI=http://uri.de/location/in/repository/file.txt FILENAME=location/to/local/file.txt
    to checkout a file from the repository located at URI to a local position defined by the FILENAME.

Changes can be made at the Client.java file. You can compile it by calling "make install". This will compile and assemble the client with its ModelBus dependencies.