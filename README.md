# Lab11_Multiprocessing_Julian_Bolan
<br>
- Brief: This README.md is for a program creates mandelbrot images that will be stitched together into a movie using a number processes to attempt to speed up / increase the efficency of the image generation code.

<br>
How to Compile:

 1. make clean
 2. make
 3. ./mandel_fork
 <br>
 OR
 <br> 
 gcc -g -o mandel_fork jpegrw.c mandel_fork.c -ljpeg

<br>
An image of the graph of processors vs time for the mandel_fork.c program has been provided below.

![Number of Processors vs Time(s)](images/CPE2600_Lab11_Proc_vs_Time_Graph.png)

<br>
Results:
    The graph show that as the number of processes increases, the speedup sees improvements in time reduction of running the program.  However, it is important to note that while the graph shows up to a count of 20 virtual processes running on 14 real processors, the time still is slightly less.  If the number of processes increased past this point, we might start to see a negative impact on the time compared to less processes. Another importatnt item to note is the graph shows diminishing returns, can be noted lucidly at and past the 5 processor count for this implementation of a mandelbrot movie program.

<br>
Lab12 Update: 
- Threads were added that compute a strip of the image.  The image is split up in threads equaling the number of sections of the image.  Each image section / strip is a rectange, each rectangle is stacked on top of eachother.  Two formulas were used for indicating the beginning and end indexes which determined how many rows per image strip.  The width remained constant, it was used to iterate through the pixels in one row, i.e. column by column left to right.  Threads were used to render the image while processes were used to generate the frame / start image rendering processes.

Both techniques seemed to yield similar results suprisingly. I varied the threads with one process for the same amount of processes I used for data collection in lab11 and compared it to my lab11 data where the processes were 1,2,5,10, and 20 and used on thread.   Since one thread and one process is default, this was a valid comparison.  I found the values to be within a few seconds on average.  In addition, the code was changed a bit, I retested some of the processor data and am basing the few seconds on average difference to this recollection of data.  Given that the threads did different parts of the program i.e. ran different code, be wary / cynical of these results.

If absolute minimal runtime is desired, 20 threads and 20 processes ran the best with a runtime of 23s with a close runner up of 15 threads and 15 processes for a runtime of 26.5s and a second runner up of 15 processes and 20 threads for a runtime of 26.877s only .3 sec difference to the first runner up. (note: 15 thr and 20 proc yielded 28.3s)


