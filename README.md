*This project has been created as part of the 42 curriculum by admoufle.*

# Philosophers

## Description

A simulation of the dining philosophers problem, in two versions: **threads
with mutexes** for the mandatory part, and **processes with semaphores** for the
bonus. Both must let several philosophers eat, think and sleep without ever
starving, and must stop the simulation when one of them dies.

The difficulty is not the eating routine but the shared state: who holds which
fork, when a philosopher last ate, and how to read that safely from several
contexts at once.

## Build

```sh
make          # mandatory version: threads and mutexes
make bonus    # bonus version: processes and semaphores
```

## Usage

```sh
./philo <number_of_philosophers> <time_to_die> <time_to_eat> <time_to_sleep> \
        [number_of_times_each_philosopher_must_eat]
```

## What is implemented

- the mandatory part under `28-05-23/`, with one thread and two mutexes per
  philosopher (one per fork, plus one guarding the "last meal" timestamp);
- the bonus part under `28-05-23/bonus_dir/`, with processes, a semaphore per
  fork and a semaphore counting available seats, which is the classic fix for
  the deadlock of the even-numbered variant.

## Notes

The repository kept the working directory name from the day the project was
finished; it will be flattened into `srcs/` and `bonus/` when the archive is
cleaned up.
