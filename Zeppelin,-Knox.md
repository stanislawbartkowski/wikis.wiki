# Zeppelin and Knox

Zeppelin is fully supported through Knox Gateway in HDP 3.1. Make sure that the following entry is added to Knox->Configs->Advanced topology panel.
```XML
            <service>
                <role>ZEPPELINUI</role>
                {{zeppelin_ui_urls}}
            </service>

            <service>
                <role>ZEPPELINWS</role>
                {{zeppelin_ws_urls}}
            </service>
```
Launch https://\<<knox host\>:8443/gateway/default/zeppelin/<br>
It is important to keep / at the end of the URL.

# Zeppelin and HTTPS
If Zeppelin is enabled for HTTPS, additional configuration is necessary.