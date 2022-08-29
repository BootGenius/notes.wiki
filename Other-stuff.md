### Get list of all dependencies from Maven project
This needs to be run on linux machine (not in MingW on Windows as sed command is not working properly there)
```
./mvnw -o dependency:list | grep ":.*:.*:compile" | sed "s/\[INFO\]    \([^:]*\):\([^:]*\):jar:\([^:]*\):compile/\1;\2;\3/" | sort -u | uniq >> dependencies.csv
```