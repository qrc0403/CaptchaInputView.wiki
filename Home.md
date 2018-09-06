Welcome to the CaptchaInputView wiki!
## implement 'com.qiu:CaptchaInputView:1.0.0'

`<com.qiu.captcha.CaptchaInputView
        android:id="@+id/captchaView"
        android:layout_marginStart="38dp"
        android:layout_marginEnd="38dp"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />`

` val inputView = findViewById<CaptchaInputView>(R.id.captchaView)

        inputView.setOnInputCompleteListener {
            Toast.makeText(this@MainActivity, "验证码：$it", Toast.LENGTH_LONG).show()
        }`