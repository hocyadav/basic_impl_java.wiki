https://www.baeldung.com/hikaricp
HikariConfig is the configuration class used to initialize a data source.

```java
public class DataSource {
    private static HikariConfig config = new HikariConfig();
    private static HikariDataSource ds;

    static {
        config.setJdbcUrl( "jdbc:mysql://localhost:3306/todo" );
        config.setUsername("root");
        config.setPassword("root1234");
        config.addDataSourceProperty("cachePrepsStmts","true");
        config.addDataSourceProperty("prepStmtCacheSize",250);
        config.addDataSourceProperty("prepStmtCacheSqlLimit" , "2048" );
        ds = new HikariDataSource(config);
    }

    private DataSource() {}

    public static Connection getConnection() throws SQLException {
        return ds.getConnection();
    }

}

```

`String sql = "INSERT INTO todo(message) VALUES(?)";`

`Connection con = DataSource.getConnection();`

`PreparedStatement pst = con.prepareStatement(sql)`

`pst.setString(1,toDo.getMessage());`

`pst.executeUpdate();//for insert and update`

```java
public class ToDoDaoJDBC implements BaseDao<ToDo> {

    @Override
    public ToDo create(ToDo toDo) {
        String sql = "INSERT INTO todo(message) VALUES(?)";
        try(Connection con = DataSource.getConnection();
            PreparedStatement pst = con.prepareStatement(sql)) {
            pst.setString(1,toDo.getMessage());
            pst.executeUpdate();
        } catch (Exception e ) {
            e.printStackTrace();
            toDo = null;
        }
        sql = "SELECT MAX(id) from todo";
        try(Connection con = DataSource.getConnection();
            PreparedStatement pst = con.prepareStatement(sql);
            ResultSet rs = pst.executeQuery()) {
            rs.next();
            toDo.setId(rs.getLong(1));

        } catch (Exception e) {
            e.printStackTrace();
            toDo = null;
        }
        return toDo;
    }

    @Override
    public ToDo findById(Long id) {

        String sql = "SELECT id, title, message FROM todo WHERE id = (?)";
        ToDo toDo = null;
        try(Connection con = DataSource.getConnection();
            PreparedStatement pst = con.prepareStatement(sql);) {
            pst.setLong(1,id);
            ResultSet rs = pst.executeQuery();
            System.out.print("Count :"+ rs.getRow());
            if(rs.next())
                toDo = new ToDo(rs.getLong(1), rs.getString(2), rs.getString(3));
            rs.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
        return toDo;
    }

    @Override
    public ToDo remove(Long id) {

        ToDo todo = findById(id);
        if(todo!=null) {
            String sql = "DELETE FROM todo WHERE id = ?";
            try (Connection con = DataSource.getConnection(); PreparedStatement pst = con.prepareStatement(sql);) {

                pst.setLong(1, id);
                pst.executeUpdate();

            } catch (Exception e) {
                e.printStackTrace();
            }
        }

        return todo;
    }

    @Override
    public ToDo update(Long id, ToDo toDo) {

        String sql = "UPDATE todo SET message = ? WHERE id = ?";
        try(Connection con = DataSource.getConnection();
            PreparedStatement pst = con.prepareStatement(sql);) {

            pst.setString(1, toDo.getMessage());
            pst.setLong(2, id);

            Integer rows = pst.executeUpdate();
            if(rows>0)
                toDo.setId(id);
            else
                toDo = null;
            return toDo;
        } catch (Exception e) {
            e.printStackTrace();
            toDo = null;
        }
        return toDo;
    }

}
```