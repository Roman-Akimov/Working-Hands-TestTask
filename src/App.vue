<script>
import dayjs from "dayjs";
import "dayjs/locale/ru";
import "dayjs/locale/en";

dayjs.locale("ru");

export default {
  name: "Calendar",
  props: {
    initialDate: {
      type: String,
      default: null,
    },
  },
  data() {
    return {
      currentLocale: "ru",
      locale: {
        weekOfMonthsRu: ["Вс", "Пн", "Вт", "Ср", "Чт", "Пт", "Сб"],
        weekOfMonthsEn: ["Su", "Mo", "Tu", "We", "Th", "Fr", "Sa"],
      },

      daysOfWeeks: [],
      currentDate: dayjs(),
      selectedDay: null,
    };
  },
  mounted() {
    if (this.initialDate) {
      this.currentDate = dayjs(this.initialDate);
      this.selectedDay = this.initialDate;
    } else {
      this.selectedDay = dayjs().format("YYYY-MM-DD");
    }

    this.daysGenerate();
  },
  watch: {
    initialDate(newDate) {
      if (newDate) {
        this.currentDate = dayjs(newDate);
        this.selectedDay = newDate;
        this.daysGenerate();
      }
    },
  },
  methods: {
    daysGenerate() {
      // Получаем информацию о текущем месяце
      const currentMonth = this.currentDate;
      // Получаем сегодняшнюю дату
      const today = dayjs().format("YYYY-MM-DD");

      const firstDayOfMonth = currentMonth.startOf("month");
      const lastDayOfMonth = currentMonth.endOf("month");
      const firstDayOfWeek = firstDayOfMonth.day();
      const daysInMonth = lastDayOfMonth.date(); // Количество дней в месяце

      this.daysOfWeeks = [];

      // Получение прошлого месяца
      for (let i = 0; i < firstDayOfWeek; i++) {
        this.daysOfWeeks.push({
          number: "",
          date: null,
          isCorrectMonth: false,
          isToday: false,
          isSelected: false,
        });
      }

      // Добавление дней текущего месяца
      for (let i = 1; i <= daysInMonth; i++) {
        const dateString = currentMonth.date(i).format("YYYY-MM-DD");
        this.daysOfWeeks.push({
          number: i,
          date: dateString,
          isCorrectMonth: true,
          isToday: dateString === today, // является ли i день сегодняшним
          isSelected: dateString === this.selectedDay,
        });
      }
    },

    // Методы переключения месяцев
    nextMonth() {
      this.currentDate = this.currentDate.add(1, "month");
      this.daysGenerate();
    },

    prevMonth() {
      this.currentDate = this.currentDate.subtract(1, "month");
      this.daysGenerate();
    },

    getFormattedHeader() {
      return this.currentDate.format("MMMM YYYY").toUpperCase();
    },

    selectDate(day) {
      if (day.isCorrectMonth && day.date) {
        this.selectedDay = day.date;
        this.daysGenerate();
        this.$emit("data-selected", day.date);
      }
    },
    // Метод для переключения языка: базово у нас будут переводы для Ru и En
    toggleLocale() {
      this.currentLocale = this.currentLocale === "ru" ? "en" : "ru";
      dayjs.locale(this.currentLocale);
      this.currentDate = dayjs(this.currentDate).locale(this.currentLocale);
      this.daysGenerate();
    },
  },
};
</script>

<template>
  <header>
    <div class="calendar">
      <header class="calendar-header">
        <button class="btn-left-month" @click="prevMonth"><</button>
        <h3>{{ getFormattedHeader() }}</h3>
        <button class="btn-right-month" @click="nextMonth">></button>
        <button class="btn-locale" @click="toggleLocale">
          {{ currentLocale === "ru" ? "EN" : "RU" }}
        </button>
      </header>

      <div
        v-for="dayOfWeek in currentLocale === 'ru'
          ? locale.weekOfMonthsRu
          : locale.weekOfMonthsEn"
        class="calendar-weeks-container"
        :key="dayOfWeek"
      >
        {{ dayOfWeek }}
      </div>

      <div class="calendar-days-grid">
        <div
          v-for="(day, index) in daysOfWeeks"
          :key="day.date || 'empty-' + index"
          :class="{
            'other-month': !day.isCorrectMonth,
            today: day.isToday,
            selected: day.isSelected,
            day: day.isCorrectMonth,
          }"
          @click="selectDate(day)"
        >
          {{ day.isCorrectMonth ? day.number : "" }}
        </div>
      </div>
    </div>
  </header>
</template>

<style scoped>
.calendar {
  font-family: Verdana, Geneva, Tahoma, sans-serif;
  font-size: 2.1ch;
  height: 340px;
  width: 340px;
  border: 2px solid rgb(53, 51, 51);
  padding: 20px;
  border-radius: 8px;
  background-color: rgb(251, 250, 250);
}
.calendar-header h3 {
  margin: 7px;
}
.calendar-header {
  justify-content: space-between;
  display: flex;
}

.calendar-header button {
  background-color: rgb(237, 234, 234);
  border-radius: 15px;
  border: 2px solid;
  height: 40px;
  width: 40px;
  cursor: pointer;
}
.btn-left-month:hover {
  transition: background-color 0.2s;
  background-color: #c8c8c8;
}
.btn-right-month:hover {
  transition: background-color 0.2s;
  background-color: #c8c8c8;
}

.calendar-weeks-container {
  display: inline-block;
  margin: 10.7px;
  color: rgb(104, 103, 103);
}

.calendar-days-grid {
  text-align: center;
  display: grid;
  grid-template-columns: repeat(7, 36px);
  gap: 5px;
}
.day {
  display: inline-block;
  width: 30px;
  margin: 8px;
  border-radius: 5px;
  transition: background-color 0.2s;
  border: 2px solid transparent;
  cursor: pointer;
}

.day:hover {
  background-color: rgb(169, 168, 168);
}

.today {
  border: 2px solid black;
  background-color: rgb(239, 239, 239);
}

.today:hover {
  background-color: rgb(147, 147, 147);
}

.selected {
  background-color: #8b8b8b;
  color: white;
}

.selected:hover {
  background-color: #575656;
}

.btn-locale:hover {
  transition: background-color 0.2s;
  background-color: #d0d0d0;
}
</style>
