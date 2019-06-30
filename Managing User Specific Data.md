```
@Repository
public interface ParentRepository extends JpaRepository<Parent, Long> {

    @Query("select parent from Parent parent where parent.user.login = ?#{principal.username}")
    List<Parent> findByUserIsCurrentUser();

}
```