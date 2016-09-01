+ Scan Wi-Fi on Respeaker (7688)

  ```
  iwpriv ra0 set SiteSurvey=1
  sleep 1
  iwpriv ra0 get_site_survey ra0
  ```

+ Scan Wi-Fi using ubus RPC

  ```
  ubus call iwinfo scan "{'device':'ra0'}"
  ```