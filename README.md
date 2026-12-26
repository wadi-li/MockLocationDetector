# MockLocationDetector
An android library to help detect mock locations

# Gradle
Add the next dependency to your _gradle.build_

    compile 'com.inforoeste.mocklocationdetector:mock-location-detector:1.0.0'

# Usage
From anywhere on your code just call the class MockLocationDetector to access the following available static methods

1. `isLocationFromMockProvider`
2. `checkForAllowMockLocationsApps`
3. `isAllowMockLocationsOn`

To detect if the location object you received is a mock just call the method `isLocationFromMockProvider` and pass
the context and the location object. This method only works on API 18+ if this method is called on lower apis it then
it will check if Allow Mock Locations is ON or not and return the result. This is the recomended method for most cases.

If you want to check if there are apps on the users phone that have "ALLOW_MOCK_LOCATIONS" permission on their
manifest just call `checkForAllowMockLocationsApps`. This method is usefull for apps that use root access to enable/disable
allow mock locations at runtime to try to fool other apps on lower apis (API 17 or lower). Also starting on Marshmallow its
no longer possible to enable/disable allow mock locations at runtime with root permissions.

Finally you can call `isAllowMockLocationsOn` to check if the system setting Allow Mock Locations is enabled or not. Be aware
that this method is deprecated and doesnt work on Marshmallow or up. If you call this method on API 23+ it will always return
false.

# Sample
You can run the sample to test the library

# License
    Copyright 2016 Stéphane Marques

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.

<!-- wadi-donate -->
## Поддержать разработку

Все программные продукты, инженерные калькуляторы и утилиты предоставляются бесплатно. Если проект оказался полезен, вы можете поддержать его дальнейшее развитие добровольным взносом.

**Поддержать через Т-Банк**

<a href=".github/donate-qr.png"><img src=".github/donate-qr.png" alt="QR-код для поддержки разработки через Т-Банк" width="220"></a>

Отсканируйте этот QR-код в вашем банковском приложении. [Открыть QR-код](.github/donate-qr.png).

100 ₽ · 300 ₽ · 500 ₽ · 1000 ₽ · Любая сумма

Добровольно · Безвозмездно · Без обязательств

Средства направляются на развитие проектов, разработку новых инструментов, тестирование, поддержку и обновление программного обеспечения.

Перечисление средств не является оплатой товаров, работ, услуг или программных лицензий и не предусматривает встречных обязательств.

**Спасибо за поддержку!**
<!-- /wadi-donate -->
