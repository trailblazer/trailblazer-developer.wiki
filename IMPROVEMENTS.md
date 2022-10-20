## taskWrap debugging

* In a deep trace, click a step `populate.band` (marked in pink) and get its compile time taskWrap in the right panel.
* Maybe even gather runtime ctx and show it, need to think about this. # TODO
![image](https://user-images.githubusercontent.com/10406/196361865-f273d952-c306-414f-9513-5fbd4505cfd8.png)

## I/O debugging

* Allow to expand/collapse I/O filters, for procs it shows the source
![image](https://user-images.githubusercontent.com/10406/196364222-e31c09c4-7c96-4d31-92cf-6186e41015c7.png)

### Runtime i/o debugging
* Click step and see keys of ingoing and outgoing ctx, and allow expanding them.
![image](https://user-images.githubusercontent.com/10406/196373151-0236afda-9d91-492e-9b60-993bf8a8403f.png)

## Runtime trace

### Expand/collapse sections/activities
![image](https://user-images.githubusercontent.com/10406/196889651-05f1aa9e-2396-40bd-97e9-abb6e47f5cf2.png)


## Circuit rendering

### shorten long task names

For example, an `Each` task doesn't look nice, yet.

![image](https://user-images.githubusercontent.com/10406/196880984-259695f4-7f83-4935-aa94-7be8ab978fa3.png)
