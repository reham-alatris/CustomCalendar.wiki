Welcome to the CustomCalendar wiki!

**Setting the number of inflated month beginning of the current month**


`custom.getPropertySetters().setInflatedMonths(3);`

`custom.montsViewPagerAdapter.notifyDataSetChanged();`

**Setting Arabic support**

`custom.getPropertySetters().setArabicSupport(true);`
`custom.setRotationY(180);`

**for engilsh**

`custom.getPropertySetters().setArabicSupport(false);`
`custom.setRotationY(0);`

**Setting font by specifying font path in Assets folder**

`custom.getPropertySetters().setDay_font_path("fonts/arial.ttf");`

**Setting day text size in float**

`custom.getPropertySetters().setDay_text_size(20);`

**Setting month name text size**

`custom.getPropertySetters().setCalendar_header_title_size(20);`

**Setting available days color **

`custom.getPropertySetters().setDay_available_text_color("#EB943E");`

**Setting disable day text color**

`custom.getPropertySetters().setDay_disable_text_color("#9B9D9F");`

**Setting calendar background color**

`custom.getPropertySetters().setCalendar_background_color("#9B9D9F");`

Setting calendar header color

`custom.getPropertySetters().setCalendar_header_background_color("#9B9D9F");`

**Set calendar header title color**

`custom.getPropertySetters().setCalendar_header_title_color("#9B9D9F");`

**Set calendar header height**

`custom.getPropertySetters().setCalendar_header_height(40);`


**Setting disable days for December for example**

**Declare integer array with the disable days in December**

`int []janDisableDays=new int[]{3,4,5,6};`

`int []febDisableDays=new int[]{3,4,5,6};`

`int []marDisableDays=new int[]{3,4,5,6};`

`int []aprDisableDays=new int[]{3,4,5,6};`

`int []mayDisableDays=new int[]{3,4,5,6};`

`int []junDisableDays=new int[]{3,4,5,6};`

`int []julDisableDays=new int[]{3,4,5,6};`

`int []augDisableDays=new int[]{3,4,5,6};`

`int []sepDisableDays=new int[]{3,4,5,6};`

`int []octDisableDays=new int[]{3,4,5,6};`

`int []novDisableDays=new int[]{3,4,5,6};`

`int []DecDisableDays=new int[]{3,4,5,6};`


`custom.getPropertySetters().setDECdays(DecDisableDays);`

**for setting disable days in January**

`custom.getPropertySetters().setJANdays(janDisableDays);`

**for setting disable days in Feb**

`custom.getPropertySetters().setFEBdays(febDisableDays);`

**for setting disable days in march**

`custom.getPropertySetters().setMARday(marDisableDays);`

**for setting disable days in April**

`custom.getPropertySetters().setAPRdays(aprDisableDays);`

**for setting disable days in May**

`custom.getPropertySetters().setMAYdays(mayDisableDays);`

**for setting disable days in June**

`custom.getPropertySetters().setJUNdays(junDisableDays);`

**for setting disable days in July**

`custom.getPropertySetters().setJULdays(julDisableDays);`

**for setting disable days in August**

`custom.getPropertySetters().setAUGdays(augDisableDays);`

**for setting disable days in September**

`custom.getPropertySetters().setSEPdays(sepDisableDays);`

**for setting disable days in October**

`custom.getPropertySetters().setOCTdays(octDisableDays);`

**for setting disable days in November**

`custom.getPropertySetters().setNOVdays(novDisableDays);`

**Setting inflated months number starting the current month**

`custom.getPropertySetters().setInflatedMonths(3);`
`custom.montsViewPagerAdapter.notifyDataSetChanged();`

**Getting user selected date**

`String date=  custom.getPropertySetters().getSelectedDate();`

