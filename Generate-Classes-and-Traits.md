EasyFast with PHP you can generate classes (DAO, MODEL) for direct communication with your database, making it much easier the developer's life, without having to write any SQL code line.

    $orm = new EasyFast\Orm\Generator();
    $schemaXml = $orm->generateSchema();
    $orm->setDir('./Model');
    $orm->setXml($schemaXml);
    $orm->createTraits();
    $orm->createClass();

Ready now you have all the classes according to your database.

__* Be sure to run to generate your classes whenever there is a change in your database.__

    
