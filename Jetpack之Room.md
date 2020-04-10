### Room
#### Room组成
- Entity
- Dao
- Database 
#### Entity
使用 Room 持久性库时，可以将相关字段集定义为实体。对于每个实体，系统会在关联的 Database 对象中创建一个表来存储这些项。您必须通过 Database 类中的 entities 数组引用实体类。
   ```
    @Entity(primaryKeys= {"installID, data"})
    public class UserData {
        public String installID;
        public Date date;
}
   ```
可以使用 @ForeignKey 注释定义该实体与实体的关系，如以下代码段所示：
```
@Entity (foreignKeys = @ForeignKey(entity = UserData.class,parentColumns = "date",childColumns = "trackDate"))
public class TrackActivity {
    public String activityName;
    public long durationTime;
    public Date trackDate;
}
```
使用 @Embedded 注释表示要解构到表中其子字段的对象。然后可以像查询其他各个列一样查询嵌套字段。
```
public class Address {
        public String street;
        public String state;
        public String city;

        @ColumnInfo(name = "post_code") public int postCode;
    }

    @Entity
    public class User {
        @PrimaryKey public int id;

        public String firstName;

        @Embedded public Address address;
    }
```
定义多对多的关系
要构建这种关系的模型，您需要创建下面三个对象：
1. 播放列表的实体类。
2. 歌曲的实体类。
3. 用于保存每个播放列表中的歌曲相关信息的中间类。
您可以将实体类定义为独立单元：
```
 @Entity
    public class Playlist {
        @PrimaryKey public int id;

        public String name;
        public String description;
    }

    @Entity
    public class Song {
        @PrimaryKey public int id;

        public String songName;
        public String artistName;
    }

```
将中间类定义为包含对 Song 和 Playlist 的外键引用的实体：
```
 @Entity(tableName = "playlist_song_join",
            primaryKeys = { "playlistId", "songId" },
            foreignKeys = {
                    @ForeignKey(entity = Playlist.class,
                                parentColumns = "id",
                                childColumns = "playlistId"),
                    @ForeignKey(entity = Song.class,
                                parentColumns = "id",
                                childColumns = "songId")
                    })
    public class PlaylistSongJoin {
        public int playlistId;
        public int songId;
    }

```
