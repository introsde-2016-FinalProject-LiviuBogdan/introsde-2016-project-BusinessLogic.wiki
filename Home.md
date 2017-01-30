#Welcome to the introsde-2016-project-BusinessLogic wiki!

## Heroku Link: https://virtual-lifecoach-business.herokuapp.com/ws/business?wsdl

### Business Logic Service
Provides system logic when working with new measures. Computes goal progress and offers feedback to the upper layer.

### SOAP request

 **savePersonMeasure**

_Description: Before saving the measure it uses the old measure of that type to compute goal progress. If the goal is completed it issues goal removal and achievement creation requests to the Storage Service. Finally it requests a picture url based on a relevant topic and returns it to the upper layer along with a message_ 

_Parameters: personId, measure_

Request Example:
``` 
<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://ws.soap.businesslogic.lifecoach/">
  <m:savePersonMeasure>
  	<personId>3</personId>
  	<measure>
  		<measureValue>20</measureValue>
  		<dateRegistered>2010-10-10</dateRegistered>
  		<measureDefinition>
  			<measureType>weight</measureType>
  		</measureDefinition>
  	</measure>
  </m:savePersonMeasure>
</soap:Body>
</soap:Envelope>
```
Response Example:
``` 
<?xml version='1.0' encoding='UTF-8'?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:savePersonMeasureResponse xmlns:ns2="http://ws.soap.businesslogic.lifecoach/">
            <person>
                <message>
                         You do not have a goal set for weight!
                         Have you thought about setting one? 
                </message>
                <link> 
                   https://pixabay.com
                         /get/e135b00f2cf31c2ad65a5854e24f4e91e67fe2c818b5194492f6c870afe9_640.jpg
                </link>
            </person>
        </ns2:savePersonMeasureResponse>
    </S:Body>
</S:Envelope>
```