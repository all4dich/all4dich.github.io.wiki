# SQL script to get information 
## 일별 사용자마다 패치 올린 개수
```SQL
SELECT  uploader_account_id, COUNT(uploader_account_id), DATE_FORMAT(created_on, '%Y-%m-%d') FROM patch_sets 
WHERE DATE_FORMAT(created_on, '%Y-%m') = '2017-11' OR DATE_FORMAT(created_on, '%Y-%m') = '2017-12' 
GROUP BY DATE_FORMAT(created_on, '%Y-%m-%d'), uploader_account_id
ORDER BY DATE_FORMAT(created_on, '%Y-%m-%d') ;
```

## 일별 패치셋 올린 사용자 수
```SQL
SELECT DATE_FORMAT(created_on, '%Y-%m-%d'), COUNT(DISTINCT uploader_account_id) FROM patch_sets 
WHERE DATE_FORMAT(created_on, '%Y-%m') = '2017-11' OR DATE_FORMAT(created_on, '%Y-%m') = '2017-12' 
GROUP BY DATE_FORMAT(created_on, '%Y-%m-%d')
ORDER BY DATE_FORMAT(created_on, '%Y-%m-%d') ;
```

## 일별 Patchset Count
```SQL
SELECT DATE_FORMAT(created_on, '%Y-%m-%d'), COUNT(revision) FROM patch_sets 
WHERE DATE_FORMAT(created_on, '%Y-%m') = '2017-11' OR DATE_FORMAT(created_on, '%Y-%m') = '2017-12' 
GROUP BY DATE_FORMAT(created_on, '%Y-%m-%d')
ORDER BY DATE_FORMAT(created_on, '%Y-%m-%d') ;
```

