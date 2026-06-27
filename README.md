# Shortest Job First (SJF) Scheduling Algorithm Simulator

## Overview

This project is a web-based simulator for the **Shortest Job First (SJF) CPU Scheduling Algorithm**. It demonstrates how the SJF scheduling technique works by accepting process information from the user, sending it to a Node.js backend for processing, and displaying the resulting Gantt Chart on the frontend.

The project is built using **HTML, CSS, JavaScript, Node.js, and Express.js**.

---

## Features

* User-friendly interface
* Enter multiple processes with burst times
* Backend implementation of the SJF scheduling algorithm
* Displays the execution order in a Gantt Chart
* Responsive and modern UI
* REST API communication between frontend and backend

---

## Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript (ES6)

### Backend

* Node.js
* Express.js
* CORS
* Dotenv

---

## Project Structure

```
SJFProject/
│
├── backend/
│   ├── routes/
│   │   └── scheduler.js
│   ├── server.js
│   ├── package.json
│   └── .env
│
└── frontend/
    ├── index.html
    ├── style.css
    └── script.js
```

---

## How the Algorithm Works

1. The user enters processes and their burst times.
2. The frontend sends the data to the backend using a POST request.
3. The backend sorts the processes in ascending order of burst time.
4. Start time and end time are calculated for every process.
5. The backend returns the Gantt Chart data.
6. The frontend displays the scheduling result.

---

## Example Input

```
P1,5
P2,3
P3,7
```

## Example Output

| Process | Start | End |
| ------- | ----: | --: |
| P2      |     0 |   3 |
| P1      |     3 |   8 |
| P3      |     8 |  15 |

---

## Installation

### Clone Repository

```
git clone https://github.com/ehtashamdaudsatti-dotcom/operatingsystemtask2ShortestJobFirsagorithm.git
```

### Navigate to Backend

```
cd backend
```

### Install Dependencies

```
npm install
```

### Start Server

```
node server.js
```

Server will run on:

```
http://localhost:5000
```

---

## Running the Frontend

Open the **frontend** folder and launch **index.html** using Live Server in Visual Studio Code.

---

## API Endpoint

### POST

```
/api/sjf
```

### Request Body

```json
{
  "processes": [
    {
      "name": "P1",
      "burst": 5
    },
    {
      "name": "P2",
      "burst": 3
    }
  ]
}
```

---

## Future Improvements

* Arrival Time support
* Waiting Time calculation
* Turnaround Time calculation
* Average Waiting Time
* Average Turnaround Time
* Animated Gantt Chart
* Process Table

---

## Author

**Ehtasham Daud Satti**

GitHub:
https://github.com/ehtashamdaudsatti-dotcom

---

## License

This project is created for educational and learning purposes.
