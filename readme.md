# Практическая работа №12. Типы активностей. Шаблоны Android Studio. Сохранение настроек с SharedPreferences
#### Изучить различные типы шаблонов активностей, предоставляемых Android Studio. Научиться создавать многоэкранные приложения с использованием разных видов окон. Освоить механизм сохранения простых пользовательских настроек с помощью SharedPreferences.

Выполнил ИНС-б-о-24-1, Пузанов Александр Александрович

### Ход выполнения практической работы (вариант 2, Реверси):
#### 1. Главный экран
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#0F1C2E"
    android:gravity="center"
    android:padding="24dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="РЕВЕРСИ"
        android:textSize="42sp"
        android:textStyle="bold"
        android:textColor="#FFFFFF"
        android:layout_marginBottom="40dp"/>

    <Button
        android:id="@+id/btn_play_game"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="ИГРАТЬ В РЕВЕРСИ"
        android:textSize="18sp"
        android:backgroundTint="#2196F3"
        android:textColor="#FFFFFF"
        android:layout_marginBottom="16dp"
        android:padding="16dp"/>

    <Button
        android:id="@+id/btn_players"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="СПИСОК ИГРОКОВ"
        android:textSize="18sp"
        android:backgroundTint="#4CAF50"
        android:textColor="#FFFFFF"
        android:layout_marginBottom="16dp"
        android:padding="16dp"/>

    <Button
        android:id="@+id/btn_winners"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="ТАБЛИЦА ПОБЕДИТЕЛЕЙ"
        android:textSize="18sp"
        android:backgroundTint="#FF9800"
        android:textColor="#FFFFFF"
        android:layout_marginBottom="40dp"
        android:padding="16dp"/>

</LinearLayout>
```
```java
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Button btnPlayGame = findViewById(R.id.btn_play_game);
        Button btnPlayers = findViewById(R.id.btn_players);
        Button btnWinners = findViewById(R.id.btn_winners);

        btnPlayGame.setOnClickListener(v -> {
            Intent intent = new Intent(MainActivity.this, GameActivity.class);
            startActivity(intent);
        });

        btnPlayers.setOnClickListener(v -> {
            Intent intent = new Intent(MainActivity.this, PlayersActivity.class);
            startActivity(intent);
        });

        btnWinners.setOnClickListener(v -> {
            Intent intent = new Intent(MainActivity.this, WinnersActivity.class);
            startActivity(intent);
        });
    }
}
```
Результат:

![img.png](img.png)
#### 2. Экран игры
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="20dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Игровое поле Реверси"
        android:textSize="26sp"
        android:textStyle="bold"/>

    <Button
        android:id="@+id/btnBack"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Назад"
        android:layout_marginTop="20dp"/>

</LinearLayout>
```
```java
public class GameActivity extends AppCompatActivity {

    private static final int BOARD_SIZE = 8;
    private static final int EMPTY = 0;
    private static final int BLACK = 1;
    private static final int WHITE = 2;

    private int[][] board = new int[BOARD_SIZE][BOARD_SIZE];
    private int currentPlayer = BLACK;

    private GridLayout gridLayout;
    private TextView tvScoreBlack, tvScoreWhite, tvCurrentPlayer;
    private Button btnNewGame, btnBackToMain;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_game);

        gridLayout = findViewById(R.id.game_board);
        tvScoreBlack = findViewById(R.id.tv_score_black);
        tvScoreWhite = findViewById(R.id.tv_score_white);
        tvCurrentPlayer = findViewById(R.id.tv_current_player);
        btnNewGame = findViewById(R.id.btn_new_game);
        btnBackToMain = findViewById(R.id.btn_back_to_main);

        setupBoard();
        updateUI();

        btnNewGame.setOnClickListener(v -> newGame());
        btnBackToMain.setOnClickListener(v -> finish());
    }

    private void setupBoard() {
        gridLayout.removeAllViews();
        gridLayout.setColumnCount(BOARD_SIZE);
        gridLayout.setRowCount(BOARD_SIZE);

        for (int row = 0; row < BOARD_SIZE; row++) {
            for (int col = 0; col < BOARD_SIZE; col++) {
                Button cell = new Button(this);
                GridLayout.LayoutParams params = new GridLayout.LayoutParams();
                params.width = 0;
                params.height = 0;
                params.columnSpec = GridLayout.spec(GridLayout.UNDEFINED, 1f);
                params.rowSpec = GridLayout.spec(GridLayout.UNDEFINED, 1f);
                cell.setLayoutParams(params);
                cell.setTextSize(32);

                final int finalRow = row;
                final int finalCol = col;

                cell.setOnClickListener(v -> onCellClick(finalRow, finalCol));

                gridLayout.addView(cell);
            }
        }

        board[3][3] = WHITE;
        board[3][4] = BLACK;
        board[4][3] = BLACK;
        board[4][4] = WHITE;
    }

    private void onCellClick(int row, int col) {
        if (board[row][col] != EMPTY || !isValidMove(row, col, currentPlayer)) {
            return;
        }

        makeMove(row, col, currentPlayer);
        updateUI();

        if (isGameOver()) {
            showGameResult();
            return;
        }

        currentPlayer = (currentPlayer == BLACK) ? WHITE : BLACK;
        updateUI();

        if (currentPlayer == WHITE) {
            gridLayout.postDelayed(this::makeAIMove, 600);
        }
    }

    private void makeMove(int row, int col, int player) {
        board[row][col] = player;
        flipPieces(row, col, player);
    }

    private void flipPieces(int row, int col, int player) {
        int opponent = (player == BLACK) ? WHITE : BLACK;
        int[][] directions = {{-1,-1},{-1,0},{-1,1},{0,-1},{0,1},{1,-1},{1,0},{1,1}};

        for (int[] dir : directions) {
            int r = row + dir[0], c = col + dir[1];
            boolean hasOpponent = false;

            while (r >= 0 && r < BOARD_SIZE && c >= 0 && c < BOARD_SIZE && board[r][c] == opponent) {
                hasOpponent = true;
                r += dir[0];
                c += dir[1];
            }

            if (hasOpponent && r >= 0 && r < BOARD_SIZE && c >= 0 && c < BOARD_SIZE && board[r][c] == player) {
                r = row + dir[0];
                c = col + dir[1];
                while (board[r][c] == opponent) {
                    board[r][c] = player;
                    r += dir[0];
                    c += dir[1];
                }
            }
        }
    }

    private boolean isValidMove(int row, int col, int player) {
        if (board[row][col] != EMPTY) return false;

        int opponent = (player == BLACK) ? WHITE : BLACK;
        int[][] directions = {{-1,-1},{-1,0},{-1,1},{0,-1},{0,1},{1,-1},{1,0},{1,1}};

        for (int[] dir : directions) {
            int r = row + dir[0], c = col + dir[1];
            boolean hasOpponent = false;

            while (r >= 0 && r < BOARD_SIZE && c >= 0 && c < BOARD_SIZE && board[r][c] == opponent) {
                hasOpponent = true;
                r += dir[0];
                c += dir[1];
            }

            if (hasOpponent && r >= 0 && r < BOARD_SIZE && c >= 0 && c < BOARD_SIZE && board[r][c] == player) {
                return true;
            }
        }
        return false;
    }

    private void makeAIMove() {
        for (int row = 0; row < BOARD_SIZE; row++) {
            for (int col = 0; col < BOARD_SIZE; col++) {
                if (isValidMove(row, col, WHITE)) {
                    makeMove(row, col, WHITE);
                    updateUI();

                    if (isGameOver()) {
                        showGameResult();
                        return;
                    }

                    currentPlayer = BLACK;
                    updateUI();
                    return;
                }
            }
        }
        // Если ходов нет — пропускаем
        currentPlayer = BLACK;
        updateUI();
    }

    private void updateUI() {
        for (int i = 0; i < gridLayout.getChildCount(); i++) {
            int row = i / BOARD_SIZE;
            int col = i % BOARD_SIZE;
            Button cell = (Button) gridLayout.getChildAt(i);

            switch (board[row][col]) {
                case BLACK:
                    cell.setText("●");
                    cell.setTextColor(getResources().getColor(android.R.color.black));
                    break;
                case WHITE:
                    cell.setText("●");
                    cell.setTextColor(getResources().getColor(android.R.color.white));
                    break;
                default:
                    cell.setText("");
                    break;
            }
        }

        int black = countPieces(BLACK);
        int white = countPieces(WHITE);

        tvScoreBlack.setText(String.valueOf(black));
        tvScoreWhite.setText(String.valueOf(white));
        tvCurrentPlayer.setText(currentPlayer == BLACK ? "Ход: Чёрные (Вы)" : "Ход: Белые (Компьютер)");
    }

    private int countPieces(int player) {
        int count = 0;
        for (int[] rowArray : board) {
            for (int cell : rowArray) {
                if (cell == player) count++;
            }
        }
        return count;
    }

    private boolean isGameOver() {
        for (int i = 0; i < BOARD_SIZE; i++) {
            for (int j = 0; j < BOARD_SIZE; j++) {
                if (board[i][j] == EMPTY &&
                        (isValidMove(i, j, BLACK) || isValidMove(i, j, WHITE))) {
                    return false;
                }
            }
        }
        return true;
    }

    private void showGameResult() {
        int black = countPieces(BLACK);
        int white = countPieces(WHITE);

        String message;
        if (black > white) message = "🎉 Вы победили! " + black + " : " + white;
        else if (white > black) message = "Белые победили " + black + " : " + white;
        else message = "Ничья! " + black + " : " + white;

        Toast.makeText(this, message, Toast.LENGTH_LONG).show();
    }

    private void newGame() {
        board = new int[BOARD_SIZE][BOARD_SIZE];
        currentPlayer = BLACK;
        setupBoard();
        updateUI();
    }
}
```
Результат:

![img_1.png](img_1.png)

Вывод при победе:

![img_5.png](img_5.png)
#### 3. Экран добавления игроков
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#0F1C2E"
    android:padding="16dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="ИГРОКИ"
        android:textSize="28sp"
        android:textStyle="bold"
        android:textColor="#FFFFFF"
        android:layout_gravity="center_horizontal"
        android:layout_marginBottom="24dp"/>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:layout_marginBottom="20dp">

        <EditText
            android:id="@+id/et_player_name"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:hint="Имя игрока"
            android:textColor="#FFFFFF"
            android:textColorHint="#888888"
            android:backgroundTint="#2196F3"
            android:padding="12dp"
            android:inputType="textPersonName"/>

        <Button
            android:id="@+id/btn_add_player"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Добавить"
            android:backgroundTint="#4CAF50"
            android:textColor="#FFFFFF"
            android:layout_marginStart="8dp"/>
    </LinearLayout>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Список игроков:"
        android:textColor="#FFFFFF"
        android:textSize="18sp"
        android:layout_marginBottom="8dp"/>

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recycler_players"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:background="#1A2A3D"
        android:padding="8dp"/>

    <Button
        android:id="@+id/btn_back_to_main"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="ВЕРНУТЬСЯ В МЕНЮ"
        android:textSize="16sp"
        android:backgroundTint="#FF5722"
        android:textColor="#FFFFFF"
        android:layout_marginTop="16dp"/>

</LinearLayout>
```
```java
public class PlayersActivity extends AppCompatActivity {

    private ArrayList<Player> playerList;
    private PlayerAdapter playerAdapter;

    private EditText etPlayerName;
    private Button btnAddPlayer, btnBackToMain;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_players);

        DataManager dm = DataManager.getInstance();
        playerList = dm.getPlayers();

        etPlayerName = findViewById(R.id.et_player_name);
        btnAddPlayer = findViewById(R.id.btn_add_player);
        btnBackToMain = findViewById(R.id.btn_back_to_main);
        RecyclerView recyclerView = findViewById(R.id.recycler_players);

        playerAdapter = new PlayerAdapter(playerList);
        recyclerView.setLayoutManager(new LinearLayoutManager(this));
        recyclerView.setAdapter(playerAdapter);

        btnAddPlayer.setOnClickListener(v -> addPlayer());
        btnBackToMain.setOnClickListener(v -> finish());

        playerAdapter.notifyDataSetChanged();
    }

    private void addPlayer() {
        String name = etPlayerName.getText().toString().trim();
        if (name.isEmpty()) {
            Toast.makeText(this, "Введите имя игрока!", Toast.LENGTH_SHORT).show();
            return;
        }

        for (Player p : playerList) {
            if (p.getName().equalsIgnoreCase(name)) {
                Toast.makeText(this, "Такой игрок уже существует!", Toast.LENGTH_SHORT).show();
                return;
            }
        }

        Player newPlayer = new Player(name);
        DataManager.getInstance().addPlayer(newPlayer);
        playerAdapter.notifyItemInserted(playerList.size() - 1);
        etPlayerName.setText("");
        Toast.makeText(this, "Игрок добавлен", Toast.LENGTH_SHORT).show();
    }
}

public class Player {
    private String name;

    public Player(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}

public class PlayerAdapter extends RecyclerView.Adapter<PlayerAdapter.PlayerViewHolder> {

    private ArrayList<Player> players;

    public PlayerAdapter(ArrayList<Player> players) {
        this.players = players;
    }

    @NonNull
    @Override
    public PlayerViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext())
                .inflate(android.R.layout.simple_list_item_1, parent, false);
        return new PlayerViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull PlayerViewHolder holder, int position) {
        Player player = players.get(position);
        holder.textView.setText(player.getName());
    }

    @Override
    public int getItemCount() {
        return players.size();
    }

    static class PlayerViewHolder extends RecyclerView.ViewHolder {
        TextView textView;

        public PlayerViewHolder(@NonNull View itemView) {
            super(itemView);
            textView = itemView.findViewById(android.R.id.text1);
            textView.setTextColor(0xFFFFFFFF);
        }
    }
}

public class DataManager {
    private static DataManager instance;
    private ArrayList<Player> players = new ArrayList<>();
    private ArrayList<Winner> winners = new ArrayList<>();

    private DataManager() {
        initializeDefaultPlayers();
    }

    public static DataManager getInstance() {
        if (instance == null) {
            instance = new DataManager();
        }
        return instance;
    }

    private void initializeDefaultPlayers() {
        if (!players.isEmpty()) return;

        addPlayerWithStats("Алексей", 7, 8);
        addPlayerWithStats("Мария", 3, 5);
        addPlayerWithStats("Дмитрий", 4, 7);
    }

    private void addPlayerWithStats(String name, int wins, int gamesPlayed) {
        Player player = new Player(name);
        players.add(player);
        winners.add(new Winner(name, wins, gamesPlayed));
    }

    public ArrayList<Player> getPlayers() {
        return players;
    }

    public ArrayList<Winner> getWinners() {
        return winners;
    }

    public void addPlayer(Player player) {
        players.add(player);
        winners.add(new Winner(player.getName(), 0, 0));
    }
}
```
Результат:

![img_2.png](img_2.png)

Новый игрок:

![img_3.png](img_3.png)
#### 4. экран с победителями
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#0F1C2E"
    android:padding="16dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="ПОБЕДИТЕЛИ"
        android:textSize="28sp"
        android:textStyle="bold"
        android:textColor="#FFFFFF"
        android:layout_gravity="center_horizontal"
        android:layout_marginBottom="24dp"/>

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Таблица лидеров"
        android:textColor="#4CAF50"
        android:textSize="18sp"
        android:layout_marginBottom="12dp"/>

    <!-- Список победителей -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recycler_winners"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:background="#1A2A3D"
        android:padding="8dp"/>

    <!-- Кнопка возвращения -->
    <Button
        android:id="@+id/btn_back_to_main"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="ВЕРНУТЬСЯ В МЕНЮ"
        android:textSize="16sp"
        android:backgroundTint="#FF5722"
        android:textColor="#FFFFFF"
        android:layout_marginTop="20dp"/>

</LinearLayout>
```
```java
public class WinnersActivity extends AppCompatActivity {

    private ArrayList<Winner> winnersList;
    private WinnerAdapter winnerAdapter;
    private Button btnBackToMain;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_winners);

        winnersList = DataManager.getInstance().getWinners();
        btnBackToMain = findViewById(R.id.btn_back_to_main);
        RecyclerView recyclerView = findViewById(R.id.recycler_winners);

        winnerAdapter = new WinnerAdapter(winnersList);
        recyclerView.setLayoutManager(new LinearLayoutManager(this));
        recyclerView.setAdapter(winnerAdapter);

        winnersList.sort((a, b) -> b.getWins() - a.getWins());
        winnerAdapter.notifyDataSetChanged();

        btnBackToMain.setOnClickListener(v -> finish());
    }
}

public class Winner {
    private String name;
    private int wins;
    private int gamesPlayed;

    public Winner(String name, int wins, int gamesPlayed) {
        this.name = name;
        this.wins = wins;
        this.gamesPlayed = gamesPlayed;
    }

    public String getName() { return name; }
    public int getWins() { return wins; }
    public int getGamesPlayed() { return gamesPlayed; }

    public void addWin() { wins++; gamesPlayed++; }
    public void addLoss() { gamesPlayed++; }

    public double getWinRate() {
        return gamesPlayed == 0 ? 0 : (double) wins / gamesPlayed * 100;
    }
}

public class WinnerAdapter extends RecyclerView.Adapter<WinnerAdapter.WinnerViewHolder> {

    private ArrayList<Winner> winners;

    public WinnerAdapter(ArrayList<Winner> winners) {
        this.winners = winners;
    }

    @NonNull
    @Override
    public WinnerViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext())
                .inflate(R.layout.item_winner, parent, false);
        return new WinnerViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull WinnerViewHolder holder, int position) {
        Winner winner = winners.get(position);

        holder.tvRank.setText((position + 1) + ".");
        holder.tvName.setText(winner.getName());
        holder.tvWins.setText(winner.getWins() + " побед");
        holder.tvWinRate.setText(String.format("%.1f%%", winner.getWinRate()));
    }

    @Override
    public int getItemCount() {
        return winners.size();
    }

    static class WinnerViewHolder extends RecyclerView.ViewHolder {
        TextView tvRank, tvName, tvWins, tvWinRate;

        public WinnerViewHolder(@NonNull View itemView) {
            super(itemView);
            tvRank = itemView.findViewById(R.id.tv_rank);
            tvName = itemView.findViewById(R.id.tv_name);
            tvWins = itemView.findViewById(R.id.tv_wins);
            tvWinRate = itemView.findViewById(R.id.tv_win_rate);
        }
    }
}
```
Результат:

![img_4.png](img_4.png)
### Контрольные вопросы:
1. Шаблоны активностей Android Studio
- Empty Activity - пустой экран для ручной разработки интерфейса
- Basic Activity - экран с FAB и базовой структурой (Toolbar + кнопка)
- Settings Activity - экран настроек на основе PreferenceFragment
- Fullscreen Activity - полноэкранный режим (игры, видео, заставки)
2. SharedPreferences используется для хранения небольших данных в виде пар ключ-значение (настройки приложения).

Типы данных:
- String
- int
- boolean
- float
- long
- Set<String>
3. Разница методов получения SharedPreferences
- getPreferences() - доступ только внутри одной Activity
- getSharedPreferences() - общий доступ по имени файла между Activity
- PreferenceManager.getDefaultSharedPreferences() - стандартные настройки приложения (используется Settings Activity)
4. Запись данных в SharedPreferences

Запись через Editor:
```java
SharedPreferences.Editor editor = prefs.edit();
editor.putString("key", "value");
editor.apply();
```

Разница:
- apply() - асинхронно, быстрее, без возврата результата
- commit() - синхронно, возвращает true/false
5. Чтение SharedPreferences

String value = prefs.getString("key", "default");

Значение по умолчанию нужно, если ключ не найден (чтобы избежать null и ошибок).
6. Settings Activity
Создаётся через New → Activity → Settings Activity

Элементы описываются в res/xml/root_preferences.xml

Там задаются:
- EditTextPreference
- SwitchPreference
- ListPreference
7. Переход между Activity (Intent)
```java
Intent intent = new Intent(CurrentActivity.this, TargetActivity.class);
startActivity(intent);
```
Intent используется для запуска другой Activity.
8. FloatingActionButton - круглая плавающая кнопка действия.

Используется для основного действия (добавить, создать и т.д.)

Присутствует в шаблонах:
- Basic Activity
- CoordinatorLayout-based шаблоны
- Material Design активности