```
DELETE users, contexts, user_characteristics, users_sync_discourse, model_has_roles, interactions
FROM users 
LEFT JOIN contexts ON contexts.id = users.context_id
LEFT JOIN user_characteristics ON user_characteristics.user_id = users.id
LEFT JOIN users_sync_discourse ON users_sync_discourse.user_id = users.id
LEFT JOIN model_has_roles ON model_has_roles.model_id = users.id AND model_has_roles.model_type = 'App\User'
LEFT JOIN interactions ON interactions.user_id = users.id
WHERE users.id = 18006
```