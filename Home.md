1
2)
###3задание###
по структуре так
    SELECT type,value,date FROM `data`  GROUP BY type  ORDER BY date DESC
но лучше так если id позволяет быть auto_increment 
    SELECT type,value,date FROM `data`  GROUP BY type  ORDER BY id DESC
