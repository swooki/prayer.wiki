# Welcome to the prayer wiki!

## Web Server: 
swooki@ cd /Users/swooki/Desktop/web/prayer
swooki$ python3 -m http.server

## Mongo Database

To run MongoDB (i.e. the mongod process) as a macOS service, run:

brew services start mongodb-community@6.0

To stop a mongod running as a macOS service, use the following command as needed:

brew services stop mongodb-community@6.0



mongod --config /usr/local/etc/mongod.conf --fork

