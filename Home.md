<!doctype html>
<html>
<head>
<title>HTML5-Full_Cheat_Sheet</title>
<style>
table{width:2500px;border:1px solid black;border-collapse:collapse;}
th{font-size:25px;border:1px solid black;border-collapse:collapse;}
td{font-size:22px%;border:1px solid black;border-collapse:collapse;}
tr{border:1px solid black;border-collapse:collapse;}
p.type{font-size:30px;}
p.tagattr{font-size:40px;}
</style>
</head>
<body>
<h1 style="text-align:center;font-size:50px">HTML5</h1>
<p class="tagattr">Tags:</p>



<p class="type">1.Basic Tags:</p>



<p class="type">2.Formatting Tags:</p>


<p class="type">3.Forms & Input Tags:</p>



<p class="type">4.Frame Tag:</p>



<p class="type">5.Image Tags:</p>



<p class="type">6.Audio & Video Tags:</p>



<p class="type">7.Link Tags:</p>



<p class="type">8.List Tags:</p>



<p class="type">9.Table Tags:</p>



<p class="type">10.Style & Semantic Tags:</p>



<p class="type">11.Meta info Tags:</p>




<p class="type">12.Programming Tags:</p>


















<p class="tagattr">Attributes:</p>

<p class="type">1.Global Attributes:</p>
<table>
<tr><th>Attributes</th><th>Vlaues</th><th>Example</th><th>Action/Result</th><th>Extra information</th></tr>
<tr><td>accesskey</td><td>Any type of character</td><td>&ltelement_name accesskey="a/A"&gt<br>&ltelement_name accesskey="1"&gt<br>&ltelement_name accesskey="."&gt</td><td>Focus or activate defined element</td><td>User will use this:<br>Chrome:[alt]+[accesskey]<br>Opera:[alt]+[accesskey]<br>Safari:[alt]+[accesskey]<br>Internet Explorer:[alt]+[accesskey]<br>Mozilla Firefox:[alt]+[accesskey]</td></tr>
<tr><td rowspan="2">class</td><td>Any character or word<br>Must begin with a-z/A-Z & can be followed by 0-9,'-','_'</td><td>&ltelement_name class="type"&gt<br>&ltelement_name class="apu_file"&gt<br>&ltelement_name class="type-name"&gt</td><td>To declare a class</td><td>This class can be used in css and javascript</td></tr>
<tr><td>Two or multiple word</td><td>&ltelement_name class="color border"&gt</td><td>To give two or multiple class for a element</td><td>By declaring multiple class the element can be used in css or javascript in different ways</td></tr>
<tr><td rowspan="2">contenteditable</td><td>true</td><td>&ltelement_name contenteditable="true"&gt</td><td>User can edit data</td><td>User can type there or erase this data while using browser<br>But this is not parmanent</td></tr>
<tr><td>false</td><td>&ltelement_name contenteditable="false"&gt</td><td>User can't edit data</td><td>Normal situation.This is the default value.</td></tr>
<tr><td>contextmenu</td><td>Any character or word</td><td>&ltelement_name contextmenu="id_name"&gt<br>For menu:<br>&ltmenu type="context" id="id_name"&gt<br>&ltmenuitem label="Refresh"&gt&lt/menuitem&gt<br>&ltmenu&gt</td><td>When user click in right button.<br> An extra item will appear.</td><td>This currenty works on Mozilla firefox</td></tr> 
<tr><td>data-*</td><td>Any word</td><td>&ltelement_name data-type="animal"&gt</td><td>This store data taht can be used in javascript</td><td>Fully for javascript</td></tr>
<tr><td rowspan="3">dir</td><td>lrt(default)</td><td>&ltelement_name dir="lrt"&gt</td><td>Left-to-right text direction.</td><td rowspan="3">The dir attribute specifies the text direction of the element's content.</td></tr>
<tr><td>rtl</td><td>&ltelement_name dir="rtl"</td><td>Right-to-left text direction.</td></tr>
<tr><td>auto</td><td>&ltelement_name dir="auto"&gt</td><td>Let the browser figure out the text direction, based on the content</td></tr>
<tr><td rowspan="3">draggable</td><td>true</td><td>&ltelement_name draggable="true"&gt</td><td>Specifies that the element is draggable.</td><td rowspan="3">The draggable attribute specifies whether an element is draggable or not.</td></tr>
<tr><td>false</td><td>&ltelement_name draggable="false"&gt</td><td>Specifies that the element in not draggable.</td></tr>
<tr><td>auto</td><td>&ltelement_name draggable="auto"&gt</td><td>Uses the default behavior of the browser.</td></tr>
<tr><td rowspan="3">dropzone</td><td>copy</td><td>&ltelement_name dropzone="true"&gt</td><td>Dropping the data will result in a copy of the dragged data.</td><td rowspan="3">The dropzone attribute specifies whether the dragged data is copied, moved, or linked, when it is dropped on an element.<br>This currently not supported in any browser</td></tr>
<tr><td>move</td><td>&ltelement_name dropzone="move"&gt</td><td>Dropping the data will result in that the dragged data is moved to the new location.</td></tr>
<tr><td>link</td><td>&ltelement_name dropzone="link"&gt</td><td>Dropping the data will result in a link to the original data.</td></tr>
<tr><td>hidden</td><td></td><td>&ltelement_name hidden&gt</td><td colspan="2">Browsers should not display elements that have the hidden attribute specified.</td></tr>
<tr><td>id</td><td>Any alphabet or word<br>Must contain at least one character<br>Must not contain any space characters</td><td>&ltelement_name id="id_name"&gt</td><td>The id attribute specifies a unique id for an HTML element.</td><td>That element can be accessed by css</td></tr>
<tr><td rowspan="191">lang<td>Lanuage_codes:<br>ab</td><td rowspan="191">&ltelement_name lang="language_code"&gt<td>Abkhazian language content.</td><td rowspan="191">lang attribute assist search engine and browsers.<br>This is a must to declare language through lang attribute in html tag.</td></tr>
<tr><td>aa</td><td>Afar language content.</td>
<tr><td>af</td><td>Afrikaans language content.</td>
<tr><td>ak</td><td>Akan language content.</td>
<tr><td>sq</td><td>Albanian language content.</td>
<tr><td>am</td><td>Amharic language content.</td>
<tr><td>ar</td><td>Arabic language content.</td>
<tr><td>an</td><td>Aragonese language content.</td>
<tr><td>hy</td><td>Armenian language content.</td>
<tr><td>as</td><td>Assamese language content.</td>
<tr><td>av</td><td>Avaric language content.</td>
<tr><td>ae</td><td>Avestan language content.</td>
<tr><td>ay</td><td>Aymara language content.</td>
<tr><td>az</td><td>Azerbaijani language content.</td>
<tr><td>bm</td><td>Bambara language content.</td>
<tr><td>ba</td><td>Bashkir language content.</td>
<tr><td>eu</td><td>Basque language content.</td>
<tr><td>be</td><td>Belarusian language content.</td>
<tr><td>bn</td><td>Bengali (Bangla) language content.</td>
<tr><td>bh</td><td>Bihari language content.</td>
<tr><td>bi</td><td>Bislama language content.</td>
<tr><td>bs</td><td>Bosnian language content.</td>
<tr><td>br</td><td>Breton language content.</td>
<tr><td>bg</td><td>Bulgarian language content.</td>
<tr><td>my</td><td>Burmese language content.</td>
<tr><td>ca</td><td>Catalan language content.</td>
<tr><td>ch</td><td>Chamorro language content.</td>
<tr><td>ce</td><td>Chechen language content.</td>
<tr><td>ny</td><td>Chichewa, Chewa, Nyanja language content.</td>
<tr><td>zh</td><td>Chinese language content.</td>
<tr><td>zh-Hans</td><td>Chinese (Simplified) language content.</td>
<tr><td>zh-hant</td><td>Chinese (Traditional) language content.</td>
<tr><td>cv</td><td>Chuvash language content.</td>
<tr><td>kw</td><td>Cornish language content.</td>
<tr><td>co</td><td>Corsican language content.</td>
<tr><td>cr</td><td>Cree language content.</td>
<tr><td>hr</td><td>Croatian language content.</td>
<tr><td>cs</td><td>Czech language content.</td>
<tr><td>da</td><td>Danish language content.</td>
<tr><td>dv</td><td>Divehi, Dhivehi, Maldivian language content.</td>
<tr><td>nl</td><td>Dutch language content.</td>
<tr><td>dz</td><td>Dzongkha language content.</td>
<tr><td>en</td><td>English language content.</td>
<tr><td>eo</td><td>Esperanto language content.</td>
<tr><td>et</td><td>Estonian language content.</td>
<tr><td>ee</td><td>Ewe language content.</td>
<tr><td>fo</td><td>Faroese language content.</td>
<tr><td>fj</td><td>Fijian language content.</td>
<tr><td>fi</td><td>Finnish language content.</td>
<tr><td>fr</td><td>French language content.</td>
<tr><td>ff</td><td>Fula, Fulah, Pulaar, Pular language content.</td>
<tr><td>gl</td><td>Galician language content.</td>
<tr><td>gd</td><td>Gaelic (Scottish) language content.</td>
<tr><td>gv</td><td>Gaelic (Manx) language content.</td>
<tr><td>ka</td><td>Georgian language content.</td>
<tr><td>de</td><td>German language content.</td>
<tr><td>el</td><td>Greek language content.</td>
<tr><td>kl</td><td>Greenlandic language content.</td>
<tr><td>gn</td><td>Guarani language content.</td>
<tr><td>gu</td><td>Gujarati language content.</td>
<tr><td>ht</td><td>Haitian Creole language content.</td>
<tr><td>ha</td><td>Hausa language content.</td>
<tr><td>he</td><td>Hebrew language content.</td>
<tr><td>hz</td><td>Herero language content.</td>
<tr><td>hi</td><td>Hindi language content.</td>
<tr><td>ho</td><td>Hiri Motu language content.</td>
<tr><td>hu</td><td>Hungarian language content.</td>
<tr><td>is</td><td>Icelandic language content.</td>
<tr><td>io</td><td>Ido language content.</td>
<tr><td>ig</td><td>Igbo language content.</td>
<tr><td>id,in</td><td>Indonesian language content.</td>
<tr><td>ia</td><td>Interlingua language content.</td>
<tr><td>ie</td><td>Interlingue language content.</td>
<tr><td>iu</td><td>Inuktitut language content.</td>
<tr><td>ik</td><td>Inupiak language content.</td>
<tr><td>ga</td><td>Irish language content.</td>
<tr><td>it</td><td>Italian language content.</td>
<tr><td>ja</td><td>Japanese language content.</td>
<tr><td>jv</td><td>Javanese language content.</td>
<tr><td>kl</td><td>Kalaallisut, Greenlandic language content.</td>
<tr><td>kn</td><td>Kannada language content.</td>
<tr><td>kr</td><td>Kanuri language content.</td>
<tr><td>ks</td><td>Kashmiri language content.</td>
<tr><td>kk</td><td>Kazakh language content.</td>
<tr><td>km</td><td>Khmer language content.</td>
<tr><td>ki</td><td>Kikuyu language content.</td>
<tr><td>rw</td><td>Kinyarwanda (Rwanda) language content.</td>
<tr><td>rn</td><td>Kirundi language content.</td>
<tr><td>ky</td><td>Kyrgyz language content.</td>
<tr><td>kv</td><td>Komi language content.</td>
<tr><td>kg</td><td>Kongo language content.</td>
<tr><td>ko</td><td>Korean language content.</td>
<tr><td>ku</td><td>Kurdish language content.</td>
<tr><td>kj</td><td>Kwanyama language content.</td>
<tr><td>lo</td><td>Lao language content.</td>
<tr><td>la</td><td>Latin language content.</td>
<tr><td>lv</td><td>Latvian (Lettish) language content.</td>
<tr><td>li</td><td>Limburgish ( Limburger) language content.</td>
<tr><td>ln</td><td>Lingala language content.</td>
<tr><td>lt</td><td>Lithuanian language content.</td>
<tr><td>lu</td><td>Luga-Katanga language content.</td>
<tr><td>lg</td><td>Luganda, Ganda language content.</td>
<tr><td>lb</td><td>Luxembourgish language content.</td>
<tr><td>gv</td><td>Manx language content.</td>
<tr><td>mk</td><td>Macedonian language content.</td>
<tr><td>mg</td><td>Malagasy language content.</td>
<tr><td>ms</td><td>Malay language content.</td>
<tr><td>ml</td><td>Malayalam language content.</td>
<tr><td>mt</td><td>Maltese language content.</td>
<tr><td>mi</td><td>Maori language content.</td>
<tr><td>mr</td><td>Marathi language content.</td>
<tr><td>mh</td><td>Marshallese language content.</td>
<tr><td>mo</td><td>Moldavian language content.</td>
<tr><td>mn</td><td>Mongolian language content.</td>
<tr><td>na</td><td>Nauru language content.</td>
<tr><td>nv</td><td>Navajo language content.</td>
<tr><td>ng</td><td>Ndonga language content.</td>
<tr><td>nd</td><td>Northern Ndebele language content.</td>
<tr><td>ne</td><td>Nepali language content.</td>
<tr><td>no</td><td>Norwegian language content.</td>
<tr><td>nb</td><td>Norwegian bokmål language content.</td>
<tr><td>nn</td><td>Norwegian nynorsk language content.</td>
<tr><td>ii</td><td>Nuosu language content.</td>
<tr><td>oc</td><td>Occitan language content.</td>
<tr><td>oj</td><td>Ojibwe language content.</td>
<tr><td>cu</td><td>Old Church Slavonic, Old Bulg language content.</td>arian
<tr><td>or</td><td>Oriya language content.</td>
<tr><td>om</td><td>Oromo (Afaan Oromo) language content.</td>
<tr><td>os</td><td>Ossetian language content.</td>
<tr><td>pi</td><td>Pāli language content.</td>
<tr><td>ps</td><td>Pashto, Pushto language content.</td>
<tr><td>fa</td><td>Persian (Farsi) language content.</td>
<tr><td>pl</td><td>Polish language content.</td>
<tr><td>pt</td><td>Portuguese language content.</td>
<tr><td>pa</td><td>Punjabi (Eastern) language content.</td>
<tr><td>qu</td><td>Quechua language content.</td>
<tr><td>rm</td><td>Romansh language content.</td>
<tr><td>ro</td><td>Romanian language content.</td>
<tr><td>ru</td><td>Russian language content.</td>
<tr><td>se</td><td>Sami language content.</td>
<tr><td>sm</td><td>Samoan language content.</td>
<tr><td>sg</td><td>Sango language content.</td>
<tr><td>sa</td><td>Sanskrit language content.</td>
<tr><td>sr</td><td>Serbian language content.</td>
<tr><td>sh</td><td>Serbo-Croatian language content.</td>
<tr><td>st</td><td>Sesotho language content.</td>
<tr><td>tn</td><td>Setswana language content.</td>
<tr><td>sn</td><td>Shona language content.</td>
<tr><td>ii</td><td>Sichuan-Yi language content.</td>
<tr><td>sd</td><td>Sindhi language content.</td>
<tr><td>si</td><td>Sinhalese language content.</td>
<tr><td>ss</td><td>Siswati language content.</td>
<tr><td>sk</td><td>Slovak language content.</td>
<tr><td>sl</td><td>Slovenian language content.</td>
<tr><td>so</td><td>Somali language content.</td>
<tr><td>nr</td><td>Southern Ndebele language content.</td>
<tr><td>es</td><td>Spanish language content.</td>
<tr><td>su</td><td>Sundanese language content.</td>
<tr><td>sw</td><td>Swahili (Kiswahili) language content.</td>
<tr><td>ss</td><td>Swati language content.</td>
<tr><td>sv</td><td>Swedish language content.</td>
<tr><td>tl</td><td>Tagalog language content.</td>
<tr><td>ty</td><td>Tahitian language content.</td>
<tr><td>tg</td><td>Tajik language content.</td>
<tr><td>ta</td><td>Tamil language content.</td>
<tr><td>tt</td><td>Tatar language content.</td>
<tr><td>te</td><td>Telugu language content.</td>
<tr><td>th</td><td>Thai language content.</td>
<tr><td>bo</td><td>Tibetan language content.</td>
<tr><td>ti</td><td>Tigrinya language content.</td>
<tr><td>to</td><td>Tonga language content.</td>
<tr><td>ts</td><td>Tsonga language content.</td>
<tr><td>tr</td><td>Turkish language content.</td>
<tr><td>tk</td><td>Turkmen language content.</td>
<tr><td>tw</td><td>Twi language content.</td>
<tr><td>ug</td><td>Uyghur language content.</td>
<tr><td>uk</td><td>Ukrainian language content.</td>
<tr><td>ur</td><td>Urdu language content.</td>
<tr><td>uz</td><td>Uzbek language content.</td>
<tr><td>ve</td><td>Venda language content.</td>
<tr><td>vi</td><td>Vietnamese language content.</td>
<tr><td>vo</td><td>Volapük language content.</td>
<tr><td>wa</td><td>Wallon language content.</td>
<tr><td>cy</td><td>Welsh language content.</td>
<tr><td>wo</td><td>Wolof language content.</td>
<tr><td>fy</td><td>Western Frisian language content.</td>
<tr><td>xh</td><td>Xhosa language content.</td>
<tr><td>yi,ji</td><td>Yiddish language content.</td>
<tr><td>yo</td><td>Yoruba language content.</td>
<tr><td>za</td><td>Zhuang, Chuang language content.</td>
<tr><td>zu</td><td>Zulu language content.</td>
<tr><td rowspan="2">spellcheck</td><td>true</td><td>&ltelement_name spellcheck="true"&gt</td><td>The element is to have its spelling and grammar checked.</td><td rowspan="2">The spellcheck attribute specifies whether the element is to have its spelling and grammar checked or not.<br>The following can be spellchecked:<br>Text values in input elements (not password)<br>Text in &lttextarea&gt elements<br>Text in editable elements: ((This means contenteditable attribute of that element should be true.))</td></tr>
<tr><td>false</td><td>&ltelement_name spellcheck="false"&gt</td><td>The element is not to be checked.</td></tr>
<tr><td>tabindex</td><td>Any number</td><td>&ltelement_name tabindex="1"&gt</td><td>Specifies the tabbing order of the element (1 is first).</td><td>The tabindex attribute specifies the tab order of an element (when the "tab" button is used for navigating).</td></tr>
<tr><td>title</td><td>Any text</td><td>&ltelement_name title="tooltip_text"&gt</td><td>Show a tooltip text for an element.</td><td>The title attribute specifies extra information about an element.<br>The information is most often shown as a tooltip text when the mouse moves over the element.</td></tr>
<tr><td rowspan="2">translate</td><td>yes</td><td>&ltelement_name translate="yes"&gt</td><td>Specifies that the content of the element should be translated.</td><td rowspan="2">The translate attribute specifies whether the content of an element should be translated or not.</td></tr>
<tr><td>no</td><td>&ltelement_name translate="no"&gt</td><td>Specifies that the content of the element should not be translated.</td>
<tr><td>Style</td><td>CSS_properties & their value </td><td>&ltelement_name style="css_property:property_value;&gt"</td><td>This will create style for contained element</td><td>This is an inline style structure</td></tr>
<tr><th>Property Type</th><th>Properties</th><th>Property Values</th><th>Action</th><th>Extra information</th>
<tr><td>Color properties</td><td>color</td>color name
</table>





<p class="type">2.Event Attributes:</p>


<p class="type">3.All Visible Element Attributes:</p>


<p class="type">4.Other Attributes:</p>



</body>
</htmL>
