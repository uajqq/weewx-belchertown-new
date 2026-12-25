# New Belchertown WeeWX skin

### See the skin in action live [here!](https://www.uajqq.com/new-belchertown)

This skin is a fork of [Pat O'Brien excellent Belchertown skin](https://github.com/poblabs/weewx-belchertown) for the [WeeWX weather software](http://weewx.com) and is modeled after [BelchertownWeather.com](https://belchertownweather.com). The original Belchertown is under active development again, so this repo will remain only loosely maintained in case users want a slightly different UI.

<table>
  <tr>
    <td width="50%">
      <img alt="Light mode front page example" src="https://github.com/user-attachments/assets/fbbf416e-9cc2-4b2b-8995-ebf9abb96bc3" width="100%" />
    </td>
    <td width="50%">
      <img alt="Dark mode front page example" src="https://github.com/user-attachments/assets/a2ff7663-c9ee-4027-88ab-5277bacc3e8b" width="100%" />
    </td>
  </tr>
</table>
<img width="1443" height="1344" alt="Beverly Hospital Weather Conditions2" src="https://github.com/user-attachments/assets/bfbcbca4-ec82-4d3a-be4b-8300e4095767" />

Features include:
* Modern, responsive card-based layoutd
* Real-time streaming updates
* Extensive charting system with full customized control on observations, historical timescale, grouping and more
* Light and dark mode support
* Forecast data
* Almanac (sun/moon) data
* Information on your closest earthquake
* Weather records -- day, week, month, year, all time
* Special views for Kiosk mode, and Raspberry Pi displays
* Many supported languages, allowing automatic translation
* All information updates automatically, so page refreshes are not necessary


## Documentation, installation, configuration

Full documentation on installation, configuration, the skin's extensive features, and troubleshooting, can be found in the [wiki](https://github.com/uajqq/weewx-belchertown-new/wiki).

If you are upgrading from a pre-2.0 version, make sure you read the installation guide carefully!

---

### Credits
* Pat O'Brien [(poblabs)](https://github.com/poblabs) for creating and coding the entire original site!
* AerisWeather/Xweather API, Pirate Weather, Open-Meteo, and the National Weather Service for current weather conditions and weather forecasts
* Windy.com for the iFrame embedded weather radar
* Bootswatch Darkly for the Bootstrap dark mode
* Highcharts Dark Unica CSS for the Highcharts dark mode
* Brian at [weather34.com](http://weather34.com) for the weather icons from the simplicty 2015 theme. Used with agreement
* Some icons remixed by michaelundwd. Thanks!

### License notes

Core New Belchertown project code is licensed under the GNU GPLv3; see [LICENSE](LICENSE). Highcharts, as well as some bundled assets, copied CSS, browser-loaded libraries, and optional runtime services, are under separate terms as noted above. Highcharts can be disabled entirely in the settings if desired. 
