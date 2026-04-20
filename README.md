# ordr-sleep-api
export default function handler(req, res) {
  const { wake = '06:30', bed = '22:30', habits = 'sunlight,bluelight,magnesium' } = req.query;

  const selectedHabits = habits.split(',');

  const HABITS = [
    { id: 'sunlight',  name: 'Morning sunlight',     rule: 'wake',  offset: 20,  direction: 'after'  },
    { id: 'caffeine',  name: 'Last caffeine',         rule: 'fixed', fixedHour: 14, fixedMin: 0       },
    { id: 'eating',    name: 'Stop eating',           rule: 'bed',   offset: 180, direction: 'before' },
    { id: 'bluelight', name: 'Blue light off',        rule: 'bed',   offset: 60,  direction: 'before' },
    { id: 'winddown',  name: 'NSDR / wind-down',      rule: 'bed',   offset: 45,  direction: 'before' },
    { id: 'magnesium', name: 'Magnesium L-threonate', rule: 'bed',   offset: 60,  direction: 'before' },
    { id: 'coolroom',  name: 'Cool your room',        rule: 'bed',   offset: 60,  direction: 'before' },
  ];

  function parseTime(val) {
    const [h, m] = val.split(':').map(Number);
    return h * 60 + m;
  }

  function getHabitMins(habit) {
    if (habit.rule === 'fixed') return habit.fixedHour * 60 + habit.fixedMin;
    const wakeMins = parseTime(wake);
    const bedMins = parseTime(bed);
    if (habit.direction === 'after') return (wakeMins + habit.offset) % 1440;
    return ((bedMins - habit.offset) + 1440) % 1440;
  }

  function pad(n) { return String(n).padStart(2, '0'); }

  function toICS(date, mins) {
    const norm = ((mins % 1440) + 1440) % 1440;
    const h = Math.floor(norm / 60);
    const m = norm % 60;
    return `${date.getFullYear()}${pad(date.getMonth()+1)}${pad(date.getDate())}T${pad(h)}${pad(m)}00`;
  }

  function uid() {
    return Math.random().toString(36).substr(2, 9) + '@ordrhealth.com';
  }

  const lines = [
    'BEGIN:VCALENDAR',
    'VERSION:2.0',
    'PRODID:-//The Ordr//Sleep Tool//EN',
    'CALSCALE:GREGORIAN',
    'METHOD:PUBLISH',
  ];

  const today = new Date();

  for (let day = 0; day < 2; day++) {
    const date = new Date(today);
    date.setDate(today.getDate() + day);

    HABITS.filter(h => selectedHabits.includes(h.id)).forEach(h => {
      const mins = getHabitMins(h);
      lines.push(
        'BEGIN:VEVENT',
        `UID:${uid()}`,
        `DTSTART:${toICS(date, mins)}`,
        `DTEND:${toICS(date, mins + 15)}`,
        `SUMMARY:${h.name} — The Ordr`,
        'DESCRIPTION:Part of your Ordr sleep protocol. ordrhealth.com',
        'BEGIN:VALARM',
        'TRIGGER:-PT0M',
        'ACTION:DISPLAY',
        `DESCRIPTION:${h.name}`,
        'END:VALARM',
        'END:VEVENT'
      );
    });
  }

  lines.push('END:VCALENDAR');

  res.setHeader('Content-Type', 'text/calendar;charset=utf-8');
  res.setHeader('Content-Disposition', 'attachment; filename="ordr-sleep-schedule.ics"');
  res.status(200).send(lines.join('\r\n'));
}
