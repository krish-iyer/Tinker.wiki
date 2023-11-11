# How to Test Verilog Modules

To test any module we first need to create true test cases which can be validated against the modules. To do so we can write a C program which can write inputs and expected outputs in to a file which then can be parsed to the testbench file for feeding inputs and generate corresponding outputs. 

Now either the testbench can verify the test or write simulated results to file, another program can then take both files(expected output file and simulation results file) into account and validate.

For the sake of standardisation across the project we can write simulated results to a file and verify the results against actual results. 

## Testing

### Generating True Test Cases

This is one of the very important step as this goes wrong the whole validation will be held against wrong test cases. 

Test cases file should be written in C language and shall accept filename as an argument which will be created and written to. Also a "-h" argument to specify the usage and format of the output. For example

```c
if(argc != 2){
    printf("Error, need one argument \n");
    return 0;
}
else if(strcmp(argv[1],"-h") == 0){
    printf("Usage           - ./demux_test true_out.txt \n");
    printf("File Format     - in ctrl out1 out2 out3 out4\\n\n");
    return 0;
}
```

Devices usually produce signed out but it could be perceived as an unsigned number For example -2 will be represented as 0xFFFFFFFE i.e 4294967294. So for easing the whole testing let's also store negative number after two's compliment.

```c
uint64_t twos_compliment(int64_t num){
    if(num < 0){
        return (~(abs(num)) +1);
    }
    else{
        return num;
    }
}
```

Do not forget to **%u** while doing **fprintf**.

To create random interger within a specific range

```c
#define MIN_NUM -5
#define MAX_NUM 5

int random_interger = (rand() % (MAX_NUM + 1 - MIN_NUM)) + MIN_NUM;
```

It would be nice if one can handle file errors. For example (use perror if you like)

```c
FILE *true_out;
true_out = fopen(argv[1], "w");

if(true_out == NULL){
    printf("Error opening file \n");
    return 0;
}
```

### Generating Simulation Output Cases

```verilog
// declare file handlers
integer sim_out;        
integer actual;

// placeholder for rejecting result while reading the file
reg [63:0] place_holder;

intial begin
    // opening file (absolute path for some reason)
    sim_out = $fopen("~/tests/demux_sim_out.txt","w");
    actual  = $fopen("~/tests/demux_true_out.txt","r");
    
    // scan inputs till EOF
    while (!$feof(actual)) begin
        #1 $fscanf(demux_actual,"%d %d %d %d %d %d\n", in, ctrl, place_holder, place_holder, place_holder, place_holder);
        $fwrite(sim_out,"%0d %0d %0d %0d %0d %0d\n",in, ctrl, out1, out2, out3, out4);
    end
end
```

After testing is done feel free to add test and sim file under **test/logs**. For standardising filename you can use **module_true_out.txt** and **module_sim_out.txt** under **module/**

### Verification

Run

```sh
$ cd Tinker
$ ./tests/bin/verify num_col path_sim_out.txt path_true_out.txt
```

For help


```sh
$ cd Tinker
$ ./tests/bin/verify -h
```

## Vivado Simulation in TCL mode

```sh
$ vivado -mode tcl
vivado% open_project demux.xpr
vivado% export_simulation -runtime 2ms
vivado% launch_simulation
vivado% close_sim
vivado% close_project
```