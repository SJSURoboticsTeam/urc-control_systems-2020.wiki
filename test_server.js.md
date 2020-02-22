```js
const express = require('express');
const app = express();
const port = 9000;

let model = {
  status: {},
  command: {},
};

app.use(function(err, req, res, next) {
  res.status(err.status || 500);
  res.render('error', {
      message: err.message,
      error: err
  });
});

let connection_counter = 0;
app.get('/', (req, res) => {
  console.log("Connection!", connection_counter++, req.headers);
  res.send('OK');
  res.status(200).end();
});

app.get('/set_command', (req, res) => {
  console.log('/set_command');
  let subsystem = req.query.subsystem;
  if (subsystem) {
    model.command[subsystem] = req.query;
    res.send('OK');
  } else {
    res.send('FAILURE');
  }
});

app.get('/get_command', (req, res) => {
  console.log('/get_command');
  let subsystem = req.query.subsystem;
  if (subsystem) {
    res.send(`${JSON.stringify(model.command[subsystem])}`);
  } else {
    res.send('FAILURE');
  }
});

app.get('/set_status', (req, res) => {
  console.log('/set_status');
  let subsystem = req.query.subsystem;
  if (subsystem) {
    model.status[subsystem] = req.query;
    res.send('OK');
  } else {
    res.send('FAILURE');
  }
});

app.get('/transfer', (req, res) => {
  let subsystem = req.query.subsystem;
  if (subsystem) {
    res.send(`${JSON.stringify(model.command[subsystem])}`);
    model.status[subsystem] = req.query;
    console.log(model);
  } else {
    res.send('FAILURE');
  }
});

app.listen(port, () => {
  console.log(`Example app listening on port ${port}!`)
});
```