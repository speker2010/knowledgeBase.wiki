<h2>Поключение Wordpress к Bitrix24</h2>
 <div>отправка заявок из формы в лиды Битрикса24</div><div>
</div><div>файл Bitrix24Webhook.php</div> содержимое файла<div>
```
    urlRest = $url_rest;
    }

    public function call($method = &#039;crm.lead.add&#039;, array $data)
    {
        $queryUrl = $this-&gt;urlRest.$method.&#039;.json&#039;;

        var_dump($data);die();

        $queryData = http_build_query($data);

        $curl = curl_init();
        curl_setopt_array($curl, array(
            CURLOPT_SSL_VERIFYPEER =&gt; 0,
            CURLOPT_POST =&gt; 1,
            CURLOPT_HEADER =&gt; 0,
            CURLOPT_RETURNTRANSFER =&gt; 1,
            CURLOPT_URL =&gt; $queryUrl,
            CURLOPT_POSTFIELDS =&gt; $queryData,
        ));

        $result = curl_exec($curl);
        curl_close($curl);

        $result = json_decode($result, 1);

        if (array_key_exists(&#039;error&#039;, $result)) {
            var_dump($result);
            return false;
        }

        return true;

    }
```

</div>Далее код вставляемый в functions.php в конкретном случае в функции валидации и отправки письма из самописной формы отправляемой через ajax<div>
</div><div>
 	require_once  get_stylesheet_directory().&#039;/Bitrix24Webhook.php&#039;; 
		(new Bitrix24Webhook())-&gt;call(&#039;crm.lead.add&#039;, [
                &#039;fields&#039; =&gt; [
                    &#039;TITLE&#039; =&gt; &#039;Заявка с cc-brow, от &#039;.$name,
                    &#039;NAME&#039; =&gt; $name,
                    &#039;SOURCE_ID&#039; =&gt; &#039;WEB&#039;, // отмечает источник заявки как &quot;сайт&quot;
                    &#039;PHONE&#039; =&gt; [
                        [&#039;VALUE&#039; =&gt; $phone, &#039;VALUE_TYPE&#039; =&gt; &#039;MOBILE&#039;  ]
                    ],
                    &#039;EMAIL&#039; =&gt; [
                        [ &#039;VALUE&#039; =&gt; $user_mail, &#039;VALUE_TYPE&#039; =&gt; &#039;HOME&#039; ]
                    ],
                    
                    &#039;COMMENTS&#039; =&gt; $gift  
                ],
                &#039;params&#039; =&gt; [
                    &#039;REGISTER_SONET_EVENT&#039; =&gt; &#039;N&#039;
                ]
            ]);
		die();
	endif;

<div>В случае если используется WCF7 можно воспользоваться следующим способом зацепиться за событие отправки письма</div><div>
</div><div>
    function send_to_bitrix24() {
    ....  
    }  
    add_action (&#039;wpcf7_mail_sent&#039;, &#039;send_to_bitrix24&#039;); 

</div><div>
<div>
</div><div>
</div>
</div>
</div>
