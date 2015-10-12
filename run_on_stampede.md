### copying the code

Use rsync to copy code between local and remote stampede machine
`rsync -avtr tacc_phoenix/ pradeepf@stampede.tacc.utexas.edu:/home1/03528/pradeepf/phoenix`

Thr trailin '/' in path, tells rsync to copy the content of the file to destination