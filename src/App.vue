<script setup>
import { ref } from "vue"

const days = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"]

const selectedDay = ref("Monday")

const timetable = {
  Monday: ["UI", "BREAK", "DJF", "LUNCH", " ADVANCED MATH", "BREAK", "GD", ""],
  Tuesday: ["DJF", "BREAK", "DJF Pract", "LUNCH", "CL", "BREAK", "VC Pract", ""],
  Wednesday: ["VC", "BREAK", "DGV", "LUNCH", "FREETIME", "BREAK", "MATH", ""],
  Thursday: ["UI/UX", "BREAK", "DJF", "LUNCH", "PHY", "BREAK", "DJF Pract", ""],
  Friday: ["DGV", "BREAK", "FR", "LUNCH", "FREETIME", "BREAK", "Sports", "Clean"]
}

const activities = {
  Monday: ["Homework", "Group discussion", "Revision"],
  Tuesday: ["Lab practice", "Group study"],
  Wednesday: ["Project work", "Freetime tasks"],
  Thursday: ["Assignments", "Coding practice"],
  Friday: ["Sports", "Cleaning", "Club activities"]
}
</script>

<template>
  <div class="container">
    <h1> Our Class Timetable</h1>

    <div class="days">
      <button
        v-for="day in days"
        :key="day"
        @click="selectedDay = day"
        :class="{ active: selectedDay === day }"
      >
        {{ day }}
      </button>
    </div>

    <table>
      <thead>
        <tr>
          <th>Day</th>
          <th>Period 1</th>
          <th>BREAK</th>
          <th>Period 2</th>
          <th>LUNCH</th>
          <th>Period 3</th>
          <th>BREAK</th>
          <th>Period 4</th>
          <th>Period 5</th>
        </tr>
      </thead>

      <tbody>
        <tr>
          <td class="day">{{ selectedDay }}</td>

          <td
            v-for="(cell, i) in timetable[selectedDay]"
            :key="i"
            :class="{
              break: cell === 'BREAK',
              lunch: cell === 'LUNCH'
            }"
          >
            {{ cell }}
          </td>
        </tr>
      </tbody>
    </table>

    <h2 class="title"> Activities for {{ selectedDay }}</h2>

    <ul class="activity-list">
      <li v-for="(act, i) in activities[selectedDay]" :key="i">
        {{ act }}
      </li>
    </ul>
  </div>
</template>

<style>
.container {
  padding: 10px;
  font-family: Arial;
}

h1 {
  text-align: center;
  margin-bottom: 10px;
  font-size: 20px;
  color: #0f172a;
}

.days {
  display: flex;
  gap: 6px;
  justify-content: center;
  margin-bottom: 10px;
  flex-wrap: wrap;
}

button {
  padding: 5px 10px;
  border: none;
  cursor: pointer;
  background: #eee;
  border-radius: 4px;
  font-size: 12px;
}

button.active {
  background: #1e3a8a;
  color: white;
  font-weight: 600;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 12px;
}

th {
  background: #2c3e50;
  color: white;
  padding: 6px;
}

td {
  border: 1px solid #e5e7eb;
  text-align: center;
  padding: 6px;
  border-radius: 4px;
}

.day {
  font-weight: bold;
  background: #1e3a8a;
}

.break {
  background: #dbeafe;
  color: #1e3a8a;
  font-weight: 600;
}

.lunch {
  background: #dcfce7;
  color: #166534;
  font-weight: 600;
}

.title {
  text-align: center;
  margin-top: 15px;
  font-size: 16px;
  color: #0f172a;
  font-weight: 700;
}

.activity-list {
  list-style: none;
  padding: 0;
  text-align: center;
}

.activity-list li {
  background: #1e293b;
  color: white;
  margin: 6px auto;
  padding: 8px;
  width: 60%;
  border-radius: 8px;
  font-size: 13px;
  font-weight: 500;
}
</style>