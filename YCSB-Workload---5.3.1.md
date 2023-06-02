
## 5.2.1 Benefits of Dirty Writes and Dirty Reads (5% hotspot write)

## Configurations:

    WORKLOAD             : YCSB		
    SYNTH_TABLE_SIZE     : 10000000		
    ZIPF_THETA           : 0		
    READ_PERC            : 1		
    WRITE_PERC           : 0		
    REQ_PER_QUERY        : 16		
    MAX_TXN_PER_PAR      : 1000		
    LONG_TXN_RATIO       : 0		
    SYNTHETIC_YCSB       : TRUE		
    POS_HS               : RANDOM		
    NUM_HS               : 1		
    READ_HOTSPOT_RATIO   : 0.5


## Result Image:
![](https://github.com/xiangyiwen/Hotspot-Friendly/blob/Hotspot-Friendly/Synthetic_YCSB_Images/syn_1.2.png)


## Throughputs:
<!-- Table 1 -->
<details id="Hekaton">
  <summary><strong>HEKATON</strong></summary>



</details>

<!-- Table 2 -->
<details id="table-2">
  <summary><strong>NO_WAIT</strong></summary>

  

</details>

<!-- Table 3 -->
<details id="table-3">
  <summary><strong>WAIT_DIE</strong></summary>

  

</details>

<!-- Table 4 -->
<details id="table-4">
  <summary><strong>TICTOC</strong></summary>

  
</details>


<!-- Table 5 -->
<details id="table-5">
  <summary><strong>SILO</strong></summary>

  

</details>


<!-- Table 6 -->
<details id="table-6">
  <summary><strong>HOTSPOT-FRIENDLY</strong></summary>



</details>



## Abort Rate:

<details>
  <summary><strong>HEKATON</strong></summary>



</details>

<details>
  <summary><strong>NO_WAIT</strong></summary>


</details>
	
<details>
  <summary><strong>WAIT_DIE</strong></summary>


</details>

<details>
  <summary><strong>TICTOC</strong></summary>



</details>    

<details>
  <summary><strong>SILO</strong></summary>



</details>    

<details>
  <summary><strong>HOTSPOT-FRIENDLY</strong></summary>


</details>    
