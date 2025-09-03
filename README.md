# CPU-Scheduling-Algorithms
An implementation of various CPU scheduling algorithms in C++.  
The algorithms included are **First Come First Serve (FCFS)**, **Round Robin (RR)**, **Shortest Process Next (SPN)**, **Shortest Remaining Time (SRT)**, **Priority Scheduling**, **Feedback (FB)**, and **Aging**.

---

## 📑 Table of Contents
- [Algorithms](#algorithms)
  - [First Come First Serve (FCFS)](#first-come-first-serve-fcfs)
  - [Round Robin (RR)](#round-robin-rr)
  - [Shortest Process Next (SPN)](#shortest-process-next-spn)
  - [Shortest Remaining Time (SRT)](#shortest-remaining-time-srt)
  - [Priority Scheduling](#priority-scheduling)
  - [Feedback (FB)](#feedback-fb)
  - [Feedback with varying time quantum (FBV)](#feedback-with-varying-time-quantum-fbv)
  - [Aging](#aging)
- [Installation](#installation)
- [Input Format](#input-format)

---

## ⚙️ Algorithms

### First Come First Serve (FCFS)
- Non-preemptive.  
- Processes are scheduled in the order of their arrival.  
- Simple, but can cause long waiting times if a long job arrives first.

---

### Round Robin (RR)
- Preemptive.  
- Each process gets a fixed time quantum in circular order.  
- Ensures fairness among processes.  
- When a process’s quantum expires, it moves to the back of the queue.

---

### Shortest Process Next (SPN)
- Non-preemptive.  
- Process with the shortest burst time is executed next.  
- Reduces average waiting time, but may starve longer processes.

---

### Shortest Remaining Time (SRT)
- Preemptive version of SPN.  
- The process with the shortest **remaining** burst time runs first.  
- Can interrupt a currently running process if a shorter one arrives.

---

### Priority Scheduling
- Non-preemptive (in this implementation).  
- Each process has a priority value.  
- Lower number = higher priority.  
- If two processes have the same priority, the one that arrived earlier is chosen.  
- Can cause starvation; usually combined with **aging** to prevent it.

---

### Feedback (FB)
- Multi-level queue scheduling.  
- Processes start in a higher-priority queue and move down if they don’t finish.  
- Short jobs get higher priority automatically.  

---

### Feedback with varying time quantum (FBV)
- Similar to FB but each level has a different time quantum.  
- Higher-priority queues have smaller quanta, lower-priority queues have larger ones.  

---

### Aging
- To prevent starvation in priority scheduling.  
- Over time, waiting processes increase their priority until they eventually execute.  

---

## 🖥️ Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/CPU-Scheduling-Algorithms.git
   cd CPU-Scheduling-Algorithms
2. Install a C++ compiler (e.g., g++):

   ```bash
   sudo apt-get install g++


3. Compile the code manually:

   ```bash
   g++ -o lab4 main.cpp


4. Run the executable:

   ```bash
   ./lab4 < input.txt

## Input Format

The program expects input in the following format:

Line 1: "trace" or "stats"

trace → prints the timeline (Gantt chart).

stats → prints statistics (waiting time, turnaround time, normalized turnaround).

Line 2: A comma-separated list of CPU scheduling policies to run.

Algorithms are represented by numbers:

1. FCFS
2. RR (Round Robin)
3. SPN
4. SRT
5. Priority Scheduling
6. FB-1 (Feedback, all queues q=1)
7. FB-2i (Feedback, q=2^i)
8. Aging


Example:
2-4 → Round Robin with quantum = 4
5 → Priority Scheduling
8-1 → Aging with quantum = 1

Line 3: Last instant of simulation (integer).

Line 4: Number of processes.

Line 5 onwards: Process descriptions.

For algorithms 1–7 (FCFS, RR, SPN, SRT, Priority, FB, FBV):
ProcessName,ArrivalTime,ServiceTime[,Priority]


Priority is only required for Priority Scheduling.

Example:

A,0,3,2
B,2,6,1

For Aging (algorithm 8):
ProcessName,ArrivalTime,Priority