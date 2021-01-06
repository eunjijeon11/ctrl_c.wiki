개발자에는 크게 세가지 종류가 있다.
* 프론트엔드 개발자 
유저와의 소통을 위해 UI, UX를 만들고, 값을 입력받거나 세팅하는 등의 일을 하는 사람.
* 백엔드 개발자  
데이터베이스, 서버 등등 화면에 보이는 것 뒤의 일을 하는 사람.
* 풀스텍 개발자  
프론트엔드와 백엔드를 모두 맡아서 하는 사람.

우리는 지금부터 백엔드 작업을 하기 위해 필요한 것들을 알아볼 것이다!
## 이 앱에서 사용할 기능들
우선 서버는 우리가 생각한 기능에서는 필요없기 때문에(돈도 든다..) 사용하지 않을 것이다. 하지만 알람, 시간표, 과목 등을 데이터베이스를 통해 저장하고 불러와야 한다. 코드는 화면을 열 때마다 새로 시작하고, 앱이 종료될때 값을 저장하는 게 아닌 반면 데이터베이스는 핸드폰에 파일로 남아 앱이 종료되어도 그대로 존재한다.
## 데이터베이스에 대해서
데이터베이스(DB)에는 여러 종류가 있지만 그냥 엑셀 같은거라고 생각하면 편할 듯 하다. 행(column)과 열(row)가 있다. 데이터베이스 회사? 브랜드?도 여러개가 있는데, 우리는 그 중에 무료이고 간단히 사용할 수 있는 SQLite database를 사용해볼 것이다.  
SQLite 를 검색해보면 홈페이지가 나오고, 여느 개발 툴과 마찬가지로 개발자 문서가 있지만, 매우매우 가독성이 떨어지고 읽기가 싫어진다(...) 그리고 사실 엄청 간단한 데이터베이스라서 기업들에서는 MongoDB나 다른 데이터베이스를 더 많이 사용하는 것 같다.  
+) SQL은 Structured Query Language의 약자이다. Query라는 구어랑 비슷한 느낌의 언어를 사용한다.
## 객체지향의 이해
자바를 사용하다보면 C나 python이랑은 다른 점이 드러난다. 자바는 객체지향언어(object oriented)인데, 초보자가 보기에는 개념이 살짝 어려울 수도 있지만, 아래 내용을 보다 낫게 이해하기 위해서 설명하려고 한다.
### 클라스 변수
코딩을 할 때 시작은 변수 선언이다.
```java
int a = 0;
```
int, string, float, char, arrayList, Map등 여러가지 자료형이 있다. 클라스 변수는 이들과 비슷하다고 생각하면 된다(실제로 같은 개념은 아닌데, 초보자 입장에선 이게 편하다). 클라스를 변수로 사용하자! 이게 객체지향의 특징인 것 같다.  
예를 들어서 여기 hat이라는 class를 정의한다고 해보자. 모자는 여러가지 속성을 가질 것이다.
```java
public class hat {
    int height;
    int color;
    boolean isHandmade;
}
```
뭐 등등등...
이제 다른 클라스에서 이 친구를 불러와보자.
```java
public class main {
    hat myHat;
}
```
이런 식으로 클라스를 변수로 사용할 수 있다. 그리고, 모자의 속성들 앞에 public을 붙여주거나 getter, setter를 만들면
```java
public class hat {
    public int height;
    public int color;
    public boolean isHandmade;
    //보통 getter setter를 정의하고 이 변수들은 private로 둔다.

    //getter
    public int getHeight() {
        return height;
    }

    //setter
    public void setHeight(int height) {
        this.height = height;
        //this.height가 맨 윗줄 height이고, 그냥 height가 함수의 인자이다.
    }

    //...다른 변수들에 대한 getter와 setter 정의...
}
```
다른 클라스에서도 접근 할 수 있다.
```java
public class main {
    hat myHat;
    myHat.height = 2; //그냥 접근하는 방법, 보통 이렇게 안함.
    myHat.setHeight(4); //setter 사용
    system.out.print(myHat.getHeight()); //4 출력
}
```
hat 변수를 여러개 만들면 각각 다른 값을 가질 수 있다.
```java
public class main {
    hat myHat1;
    hat myHat2;

    myHat1.setHeight(4);
    system.out.print(myhat1.getHeight()); //4 출력

    myHat2.setHeight(7);
    system.out.print(myHat2.getHeight()); //7출력
}
```
이걸 이용하면 다양한 것들을 할 수 있는데, 예를 들면
```java
public class main {
    ArrayList<hat> hatItems = new ArrayList<>();
    //arrayList의 형식으로 사용하거나(리사이클러뷰에서 많이 쓰임)
    void function(hat myHat) {...}
    //함수의 인자로도 사용할 수 있다.
}
```
나도 객체지향에 대해서 완벽하게 이해한건 아니지만,,, 객체지향적 사고는 많은 (어려운!) 자바 예제들을 이해하는데 많은 도움을 주었담ㅎㅎ
## SQLite DB
안드로이드 스튜디오에서 SQLite DB를 사용하려면 query를 이용해서 그때그때 구현해줘도 되지만, 전역변수를 정의해놓고 쓰면 훨씬 편하게 사용할 수 있다. 그러기 위해서 지금 파일에 존재하는 것들은 다음과 같다:
* 데이터의 column을 정의해 둔 Databases 클라스. `BaseColumns`를 상속받는다.
* `SQLiteOpenHelper`를 상속받고, 데이터베이스 이름, 버전, `onCreate`가 정의된 클라스.(DBOpenHelper의 내부 클라스이다)
* 데이터베이스 생성, 오픈과 데이터 입력/삭제/수정을 담당할 전역함수를 정의해둔 DBOpenHelper클라스.
### 1. public class DataBases
일단 우리 앱에서 필요한 데이터베이스가 알람, 시간표, 과목 이렇게 3개이기 때문에 DataBase도 3개가 필요하다. 그래서 아래처럼 내부 클라스로 Database 3개를 만들었다. 이 친구들을 클라스 변수라고 생각하면 된다.  
```java

public class DataBases {

    public static final class CreateAlarmDB implements BaseColumns {
        public static final String TABLE_NAME = "alarmDB";
        public static final String ALARM_NAME = "alarmName";
        public static final String HOUR = "hour";
        public static final String MIN = "min";
        public static final String USE_DAY = "useDay";
        public static final String  ON_OFF = "onOff";
        public static final String CREATE = "create table if not exists " + TABLE_NAME +
                "(" + _ID + " integer primary key autoincrement, "
                + ALARM_NAME + " text not null , "
                + HOUR + " integer not null , "
                + MIN + " integer not null , "
                + USE_DAY + " text not null , "
                + ON_OFF + " integer not null );";
    }

    public static final class CreateSubjectDB implements BaseColumns {
        public static final String TABLE_NAME = "subjectDB";
        public static final String SUBJECT_NAME = "subjectName";
        public static final String ID = "id";
        public static final String PASSWORD = "password";
        public static final String COLOR = "color";
        public static final String ALARM_BEFORE = "alarm_before";
        public static final String USE_ALARM = "useAlarm";
        public static final String CREATE = "create table if not exists " + TABLE_NAME +
                "(" + _ID + " integer primary key autoincrement, "
                + SUBJECT_NAME + " text not null , "
                + ID + " text not null , "
                + PASSWORD + " text not null , "
                + COLOR + " integer not null , "
                + USE_ALARM + " integer not null , "
                + ALARM_BEFORE + " integer not null );";
    }

    public static final class CreateTimetableDB implements BaseColumns {
        public static final String TABLE_NAME = "timetableDB";
        public static final String MON = "mon";
        public static final String TUE = "tue";
        public static final String WED = "wed";
        public static final String THU = "thu";
        public static final String FRI = "fri";
        public static final String SAT = "sat";
        public static final String SUN = "sun";
        public static final String CREATE = "create table if not exists " + TABLE_NAME +
                "(" + _ID + " integer primary key autoincrement, "
                + MON + " text not null , "
                + TUE + " text not null , "
                + WED + " text not null , "
                + THU + " text not null , "
                + FRI + " text not null , "
                + SAT + " text not null , "
                + SUN + " text not null );";
    }
}

```
위에서부터 알람, 과목, 시간표 순이다. 여기에서는 column의 종류를 정해줄 필요가 있는데, 엑셀의 A,B,C,D...를 대신한다고 생각하면 된다. _ID는 엑셀의 1,2,3,4...를 뜻하고, 정수이며 자동으로 증가한다. CREATE라는 문자열은 나중에 SQliteOpenHelper에서 onCreate가 호출되었을 때 사용될 것이다. 저게 Query로 데이터베이스를 만드는 코드이다.
* alarmDB의 생김새  
    |_ID|alarmName|hour|min|useDay|onOff|
    |:---:|:---:|:---:|:---:|:---:|:---:|
    |1|"기상"|7|30|"1011010"|true|
    |2|"운동"|16|0|"0110111"|false|
* timetableDB의 생김새
    | _ID | mon | tue | wed |thu|fri|sat|sun|
    |:---:|:---:|:---:|:---:|:---|:---:|:---:|:---:|
    |1|"과학"|"국어"|"수학"|"음악"|"창체"|
    |2|"체육"|"정보"|"종교"|"예배"|"불어"|
* subjectDB의 생김새
    | _ID |subjectName|id|password|color|alarmBefore|useAlarm|
    |:---:|:---:|:---:|:---:|:---|:---:|:---:|
    |1|"과학"|"1111111111"|"1234"|23487|5|1|
    |2|"체육"|"2222222222"|"12345"|38470| |0|

### 2. public class DBOpenHelper
아래 내용을 이해하려 하진 말고... 그냥 이런 식이라는 것만 알면 된다. 편의상 알람 데이터베이스에 관한 것 빼고 지워놓았다.
```java
public class DBOpenHelper {

    private final Context mContext;
    private AlarmDBHelper alarmDBHelper;
    private static SQLiteDatabase aDB;

    private static class AlarmDBHelper extends SQLiteOpenHelper {

        private static final String DB_NAME = "AlarmDataBase.db";
        private static final int DB_Version = 1;

        public AlarmDBHelper(@Nullable Context context, @Nullable String name, @Nullable SQLiteDatabase.CursorFactory factory, int version) {
            super(context, name, factory, version);
        }

        @Override
        public void onCreate(SQLiteDatabase db) {
            db.execSQL(DataBases.CreateAlarmDB.CREATE);
        }

        @Override
        public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
            db.execSQL("DROP TABLE IF EXISTS " + DataBases.CreateAlarmDB.TABLE_NAME);
            onCreate(db);
        }
    }

    public DBOpenHelper(Context context) {
        this.mContext = context;
    } //이 친구는 생성자이다.

    public DBOpenHelper open(String DBName) throws SQLException {
        switch (DBName) {
            case "alarm":
                alarmDBHelper = new AlarmDBHelper(mContext, AlarmDBHelper.DB_NAME, null, AlarmDBHelper.DB_Version);
                aDB = alarmDBHelper.getWritableDatabase();
                break;
            //시간표, 과목에 대한 case도 있음
        }
        return this;
    }

    public void create(String DBName) {
        switch (DBName) {
            case "alarm":
                alarmDBHelper.onCreate(aDB);
                break;
            //시간표, 과목에 대한 case도 있음
        }
    }

    public void close(String DBName) {
        switch (DBName) {
            case "alarm":
                aDB.close();
                break;
            //시간표, 과목에 대한 case도 있음
        }
    }

    //insert
    public boolean insertAlarm(AlarmData alarmData) {
        ContentValues values = new ContentValues();

        values.put(DataBases.CreateAlarmDB.ALARM_NAME, alarmData.getAlarmName());
        values.put(DataBases.CreateAlarmDB.HOUR, alarmData.getHour());
        values.put(DataBases.CreateAlarmDB.MIN, alarmData.getMin());
        boolean[] Day = alarmData.getDay();
        String useDay = "";
        for (boolean b : Day) {
            String  dayInt = b ? "1" : "0";
            useDay = useDay.concat(dayInt);
        }
        values.put(DataBases.CreateAlarmDB.USE_DAY, useDay);
        values.put(DataBases.CreateAlarmDB.ON_OFF, alarmData.getOnOff() ? 1 : 0);

        return aDB.insert(DataBases.CreateAlarmDB.TABLE_NAME, null, values) > 0;
    }

    //update(수정)
    public boolean updateAlarm(long id, AlarmData alarmData) {
        ContentValues values = new ContentValues();

        values.put(DataBases.CreateAlarmDB.ALARM_NAME, alarmData.getAlarmName());
        values.put(DataBases.CreateAlarmDB.HOUR, alarmData.getHour());
        values.put(DataBases.CreateAlarmDB.MIN, alarmData.getMin());
        boolean[] Day = alarmData.getDay();
        String useDay = "";
        for (boolean b : Day) {
            useDay = useDay.concat(String.valueOf(b));
        }
        values.put(DataBases.CreateAlarmDB.USE_DAY, useDay);
        values.put(DataBases.CreateAlarmDB.ON_OFF, alarmData.getOnOff() ? 1 : 0);

        return aDB.update(DataBases.CreateAlarmDB.TABLE_NAME, values, "_id=" + id, null) > 0;
    }

    public boolean deleteColumn(long id, String DBName) {
        boolean isDelete = false;
        switch (DBName) {
            case "alarm":
                isDelete = aDB.delete(DataBases.CreateAlarmDB.TABLE_NAME, "_id=" + id, null) > 0;
                break;
            //시간표, 과목에 대한 case도 있음
        }
        return isDelete;
    }

    public Cursor selectColumns(String DBName) {
        Cursor cursor = null;
        switch (DBName) {
            case "alarm":
                cursor = aDB.query(DataBases.CreateAlarmDB.TABLE_NAME, null, null, null, null, null, null);
                break;
            //시간표, 과목에 대한 case도 있음
        }
        return cursor;
    }

    public void deleteAllColumns(String DBName) {
        switch (DBName) {
            case "alarm":
                aDB.delete(DataBases.CreateAlarmDB.TABLE_NAME, null, null);
                break;
            //시간표, 과목에 대한 case도 있음
        }
    }
}
```
여기에 쓰여진 public 함수를 사용할 줄만 알면 된다.
* 공통으로 쓰이는 함수  
    |return형|함수|설명|
    |---|---|---|
    |DBOpenHelper|open(String DBName)|DBName으로 alarm, subject, timetable 중 하나를 넣으면 됨.|
    |void|close(String DBName)|''|
    |boolean|deleteColumn(long id, String DBName)|해당 id 위치의 데이터 삭제, 성공적으로 삭제되면 true를 반환한다.|
    |Cursor|selectColumns(String DBName)|데이터를 읽어올 때 사용(아래에 예제)|
    |void|deleteAllColumns(String DBName)|모든 데이터 삭제|
* 알람 디비 관련 함수
    |return형|함수|설명|
    |---|---|---|
    |boolean|insertAlarm(AlarmData alarmData)|새 데이터를 데이터베이스 마지막 줄에 추가한다.|
    |boolean|updateAlarm(long id, AlarmData alarmData|해당 위치에 있던 데이터를 새 데이터로 바꿈|
* 과목 디비 관련 함수
    |return형|함수|설명|
    |---|---|---|
    |boolean|insertSubject(SubjectData subjectData)|새 데이터를 데이터베이스 마지막 줄에 추가한다.|
    |boolean|updateSubject(long id, SubjectData subjectData)|해당 위치에 있던 데이터를 새 데이터로 바꿈|
* 시간표 디비 관련 함수
    |return형|함수|설명|
    |---|---|---|
    |boolean|insertClasses(SubjectData subjectData)|새 데이터를 데이터베이스 마지막 줄에 추가한다.|
    |boolean|updateClasses(long id, SUbjectData, subjectData)|해당 위치에 있던 데이터를 새 데이터로 바꿈|

이 함수들을 사용할 때는 우선 DBOpenHelper 변수를 선언한 후 사용하면 된다.
```java
public class MainActivity extends AppCompatActivity {
    DBOpenHelper dbOpenHelper;
    String ALARM_DB = "alarm"
    
        //onCreate 내부
        dbOpenHelper.open(ALARM);
}
```  
cursor를 사용해서 데이터를 읽는 방법을 알아보자.
```java
ArrayList<String> arrayIndex = new ArrayList<>();

//onCreate 내부
Cursor cursor = dbOpenHelper.selectColumns(SUBJECT);
while (cursor.moveToNext()) {
    String tempIndex = cursor.getString(cursor.getColumnIndex("_id"));
    String tempSubjectName = cursor.getString(cursor.getColumnIndex("subjectName"));
    String tempID = cursor.getString(cursor.getColumnIndex("id"));
    String tempPW = cursor.getString(cursor.getColumnIndex("password"));
    int tempColor = cursor.getInt(cursor.getColumnIndex("color"));
    String tempAlarmTime = cursor.getString(cursor.getColumnIndex("alarm_before"));
    boolean tempUseAlarm = (cursor.getInt(cursor.getColumnIndex("useAlarm")) != 0);
    arrayIndex.add(tempIndex);
    }
cursor.close(); //DBOpenHelper의 close와는 다른 함수이다. Cursor 클라스의 함수니까...이걸 이해하면 객체지향 이해 성공!
```
index를 저장해둬야 나중에 데이터 삭제, 업뎃이 가능하다.
```java
//position은 클릭된 리사이클러뷰 position
String SUBJECT = "subject";
Long nowIndex = Long.parseLong(arrayIndex.get(position));
dbOpenHelper.deleteColumn(nowIndex, SUBJECT);
```
DB를 `open()`하면 꼭 `close()`를 해줘야한다.
```java
@Override
protected void onPause() {
    super.onPause();
    dbOpenHelper.close(SUBJECT);
} //현재 화면에서 다른 화면으로 넘어갈 때 닫기

@Override
protected void onResume() {
    super.onResume();
    dbOpenHelper.open(SUBJECT);
} //화면이 다시 시작되면 열기
```
`onPause()`, `onResume()`, `onCreate()`에 관한건 activity 생명주기나 fragment 생명주기를 참고하면 됨!