# C programming flow for creating a new file

<details>
  <summary>Create a new file, named "testfile.nc".</summary>
  <pre>
  MPI_Comm comm = MPI_COMM_OWRLD;
  char *filename = "testfile.nc";
  MPI_Info info = MPI_INFO_NULL;
  int cmode, ncid;</pre><pre>
  cmod = NC_CLOBBER | NC_64BIT_DATA;
  ncmpi_create(comm, filename, cmode, info, &ncid);</pre>
</details>
<details>
  <summary>Define two dimensions, namely "lat" and "lon".</summary>
  <pre>
  MPI_Offset latitude  = 100;
  MPI_Offset logtitude = 100;
  int dimid[2];</pre><pre>
  ncmpi_def_dim(ncid, "lat", latitude,  &dimid[0]);
  ncmpi_def_dim(ncid, "lon", logtitude, &dimid[1]);</pre>
</details>
<details>
  <summary>Define a 2D variable of size 100x100.</summary>
  <pre>
  int varid;
  ncmpi_def_var(ncid, "topo", NC_FLOAT, 2, dimid, &varid);</pre>
</details>
<details>
  <summary>Add two attributes to the variable "topo".</summary>
  <pre>
  char *attr = "grid cell topography";
  ncmpi_put_att_text(ncid, varid, "long_name", strlen(attr), attr);
  attr = "m"; /* unit in meters */
  ncmpi_put_att_text(ncid, varid, "units", strlen(attr), attr);</pre>
</details>
<details>
  <summary>Exit define mode and enter data mode.</summary>
  <pre>
  ncmpi_enddef(ncid);</pre>
</details>
<details>
  <summary>Write a subarray of size 10x20 to variable "topo".</summary>
  <pre>
  int rank;
  float buf[10][20];
  MPI_Offset start[2], count[2];</pre><pre>
  MPI_Comm_rank(comm, &rank);
  start[0] = 0;
  start[1] = 5 * rank;
  count[0] = 10;
  count[1] = 20;
  ncmpi_put_vara_float_all(ncid, varid, start, count, &buf[0][0]);</pre>
</details>
<details>
  <summary>Close the file.</summary>
  <pre>
  ncmpi_close(ncid);</pre>
</details>

