1
### 2 задание ###

`CREATE TABLE IF NOT EXISTS `authors` (`
  ``author_id` int(11) NOT NULL AUTO_INCREMENT,`
  ``author_name` varchar(255) NOT NULL,`
  `PRIMARY KEY (`author_id`)`
`) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=3 ;`

`--`
`-- Дамп данных таблицы `authors``
`--`

`INSERT INTO `authors` (`author_id`, `author_name`) VALUES`
`(1, 'автор 1'),`
`(2, 'автор 2');`

`-- --------------------------------------------------------`

`--`
`-- Структура таблицы `books``
`--`

`CREATE TABLE IF NOT EXISTS `books` (`
  ``book_id` int(11) NOT NULL AUTO_INCREMENT,`
  ``book_name` varchar(255) NOT NULL,`
  `PRIMARY KEY (`book_id`)`
`) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=3 ;`

`--`
`-- Дамп данных таблицы `books``
`--`

`INSERT INTO `books` (`book_id`, `book_name`) VALUES`
`(1, 'книга 1'),`
`(2, 'книга 2');`

`-- --------------------------------------------------------`

`--`
`-- Структура таблицы `relation_books_authors``
`--`

`CREATE TABLE IF NOT EXISTS `relation_books_authors` (`
  ``book_id` int(11) NOT NULL,`
  ``author_id` int(11) NOT NULL,`
  `UNIQUE KEY `author_id` (`author_id`,`book_id`)`
`) ENGINE=InnoDB DEFAULT CHARSET=utf8;`

`--`
`-- Дамп данных таблицы `relation_books_authors``
`--`

`INSERT INTO `relation_books_authors` (`book_id`, `author_id`) VALUES`
`(1, 1),`
`(2, 1),`
`(1, 2);`

###3 задание###
по структуре так
   ` SELECT type,value,date FROM `data`  GROUP BY type  ORDER BY date DESC`
но лучше так если id позволяет быть auto_increment 
    `SELECT type,value,date FROM `data`  GROUP BY type  ORDER BY id DESC`
