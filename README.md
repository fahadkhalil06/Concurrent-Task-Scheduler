<div align="center">

# ⚙️ Concurrent Task Scheduler

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=21&pause=1100&color=38BDF8&center=true&vCenter=true&width=760&lines=CPU+Scheduling+Algorithms;Processes+%26+Inter-Process+Communication;POSIX+Threads+%7C+Mutexes+%7C+Semaphores;An+Operating+Systems+Lab+Project" alt="Animated project title" />

**A menu-driven C application that brings CPU scheduling, process management, threads, synchronization, and IPC together in one educational project.**

<br/>

![Language](https://img.shields.io/badge/Language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Ubuntu%20Linux-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Concurrency](https://img.shields.io/badge/Concurrency-POSIX%20Threads-2563EB?style=for-the-badge)
![Course](https://img.shields.io/badge/Course-Operating%20Systems-475569?style=for-the-badge)

</div>

---

## 📌 Project Overview

The **Concurrent Task Scheduler** is a terminal-based application developed in **C** for the Operating Systems Lab. It lets users add computational tasks, choose a CPU scheduling algorithm, view the scheduling order, and execute tasks using either POSIX threads or forked child processes.

The project combines several operating-system concepts that are often studied separately: CPU scheduling, process creation, inter-process communication, multithreading, synchronization, and file operations.

> **Project type:** University team project  
> **Course:** CSCL 3107 — Operating Systems Lab  
> **Environment:** Ubuntu Linux  
> **Programming language:** C

## ✨ Main Features

- **Task management:** Add tasks, view the task queue, clear tasks, and choose task priorities.
- **Six scheduling options in the submitted C source:** FCFS, SJF, SRTF, Preemptive Priority, Round Robin, and Multi-level Queue.
- **Gantt chart:** Display the scheduled execution order in a text-based chart.
- **Scheduling metrics:** Calculate waiting time, turnaround time, and response time, including averages.
- **Algorithm comparison:** Compare the average metrics from multiple scheduler runs.
- **Thread-based execution:** Use POSIX threads with a producer-consumer buffer, mutex locks, and semaphores.
- **Process-based execution:** Create child processes with `fork()`, coordinate with `wait()`, and transfer results through pipes.
- **Task execution:** Run factorial, prime-check, Fibonacci, array-sort, and digit-reversal tasks.
- **File logging:** Save each run's algorithm, task information, metrics, and results under `./logs/`.

## 🧠 Scheduling Algorithms

| Algorithm | Scheduling approach | Description |
|---|---|---|
| FCFS | Non-preemptive | Runs tasks in arrival order. |
| SJF | Non-preemptive | Selects the available task with the shortest burst time. |
| SRTF | Preemptive | Selects the task with the shortest remaining time. |
| Priority | Preemptive | Selects tasks according to priority; a higher value represents higher priority. |
| Round Robin | Preemptive | Gives tasks a fixed time quantum in rotation. |
| Multi-level Queue | Multiple queues | Separates tasks into priority levels and applies different time-sharing behaviour by level. |

## 🧮 Available Task Types

| Task | What it does |
|---|---|
| Factorial | Calculates the factorial of an input integer. |
| Prime Check | Checks whether an input integer is prime. |
| Fibonacci | Calculates a Fibonacci number for the selected position. |
| Array Sort | Generates an array and sorts it using bubble sort. |
| Reverse Digits | Reverses the digits of an integer. |

The program estimates each task's burst time from its type and input size using the `auto_burst()` function. These values are scheduling estimates for the lab simulation, not measurements of actual CPU execution time.

## 🏗️ How the Program Works

1. Add computational tasks and assign a priority.
2. Choose one of the scheduling algorithms.
3. The scheduler determines the execution order and calculates timing metrics.
4. Review the Gantt chart and metrics table.
5. Choose thread-based execution, process-based execution, or skip execution.
6. The program saves a log file so results can be reviewed and compared.

### Program Flow

```mermaid
flowchart TD
    A([Start]) --> B[Main Menu]
    B --> C[Add / View Tasks]
    C --> D[Select Scheduling Algorithm]
    D --> E[Build Schedule]
    E --> F[Display Gantt Chart and Metrics]
    F --> G{Choose Execution Mode}
    G -->|Threads| H[Producer-Consumer with Mutex and Semaphores]
    G -->|Processes| I[Fork Child Processes and Transfer Results by Pipes]
    G -->|Skip| J[Scheduling Only]
    H --> K[Save Run Log]
    I --> K
    J --> K
    K --> L[Compare Results or Return to Menu]
    L --> B
```

## 🧰 Technologies & Operating-System Concepts

| Technology / concept | How it is used |
|---|---|
| C | Main programming language. |
| GCC | Compiles the program on Linux. |
| Ubuntu Linux | Target environment for running the application. |
| `fork()`, `wait()`, `exit()` | Create and manage child processes. |
| Pipes (`pipe()`, `read()`, `write()`) | Transfer task results between child and parent processes. |
| POSIX threads (`pthread`) | Run task workers as threads. |
| Mutex locks | Protect shared buffers and result data. |
| Semaphores | Coordinate producer-consumer buffer availability. |
| File I/O | Save and read scheduler run logs. |
| CPU scheduling | Demonstrate FCFS, SJF, SRTF, Priority, Round Robin, and Multi-level Queue. |

## ▶️ Build and Run

### Requirements

- Ubuntu Linux or another Linux environment with GCC and POSIX thread support.
- GCC compiler.
- Terminal access.

### 1. Prepare the source file

The submitted archive contains the C source inside `Project Code.txt`. Copy the C code into a file named `task_scheduler.c`. **Do not include the non-code `Code link:` note appended at the end of the text file.**

### 2. Compile

```bash
gcc -Wall -Wextra task_scheduler.c -o task_scheduler -pthread -lm
```

### 3. Run

```bash
./task_scheduler
```

The application opens a terminal menu where tasks can be added, scheduled, executed, compared, and logged.

## 📊 Output and Logs

A scheduler run can display:

- A text-based Gantt chart showing task execution order.
- A task metrics table containing arrival time, burst time, priority, waiting time, turnaround time, and response time.
- Average waiting, turnaround, and response times.
- Task results from thread-based or process-based execution.
- Algorithm comparison results.

Log files are created in the `./logs/` directory. The program also includes a menu option to list and view saved logs.

## 👨‍💻 My Contribution

As a team member, my assigned contribution was:

- Implementing **First Come First Serve (FCFS)** scheduling.
- Implementing **Shortest Job First (SJF)** scheduling.
- Working on **Gantt chart generation** to visualize the scheduled task order.

This work helped me understand how scheduling policies affect task waiting time and turnaround time, and how to represent a CPU schedule visually.

## 📚 Concepts I Learned

- How CPU scheduling algorithms determine task execution order.
- The difference between preemptive and non-preemptive scheduling.
- How waiting time, turnaround time, and response time are calculated.
- How processes are created and managed in Linux.
- How pipes provide inter-process communication.
- How threads share memory and why synchronization is necessary.
- How mutexes and semaphores help coordinate concurrent work.
- How file operations can be used to maintain execution logs.

## ⚠️ Scope & Implementation Notes

- This is an **Operating Systems Lab demonstration**, not a production operating-system scheduler.
- The submitted report and presentation describe four scheduling algorithms and three task types. The submitted C source currently contains six scheduling choices and five task types; this README documents the source-code version.
- Burst times are assigned by a simple input-based estimation function for scheduling practice. They do not represent measured runtime.
- Task results and scheduler state are held in memory during execution; run summaries are written to log files.
- The source code uses `long long` for several numeric results, so large factorial and Fibonacci inputs can exceed the range of that data type.

## 🚀 Future Improvements

- Add input validation and safer bounds for computational tasks.
- Improve scheduling test cases and automated validation of metric calculations.
- Persist task definitions and comparison history between program runs.
- Add clearer error handling for process, pipe, thread, and file operations.
- Provide a more visual interface for Gantt charts and algorithm comparisons.

---

<div align="center">

**Built as a hands-on project to connect Operating Systems theory with practical C programming.**

_University Team Project · Operating Systems Lab · SZABIST Islamabad_

</div>
