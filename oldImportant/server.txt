const express = require('express');
const cors = require('cors');
const bodyParser = require('body-parser');

require('./db');

const alunosRouter = require('./routes/alunos');

const app = express();

app.use(cors());
app.use(bodyParser.json());

app.use('/alunos', alunosRouter);

const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server running at http://127.0.0.1:${PORT}/`);
});

