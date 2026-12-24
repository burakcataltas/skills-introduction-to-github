<!--
  <<< Author notes: Step 3 >>>
  Just a historic note: the previous version of this step forced the learner
  to write a pull request description,
  checked that `main` was the receiving branch,
  and that the file was named correctly.
-->

## Adım 3: Pull request açın

_Bu commit'i başarıyla oluşturduk! :sparkles:_

Proje üzerinde bir değişiklik yapıp commit oluşturduğunuza göre, önerilen değişikliğinizi pull request üzerinden paylaşmanın zamanı geldi!

**Pull request nedir?**: İş birliği bir _[pull request](https://docs.github.com/en/get-started/quickstart/github-glossary#pull-request)_ üzerinden gerçekleşir. Pull request, dalınızdaki değişiklikleri diğer kullanıcılara gösterir ve değişikliklerin kabul edilmesini, reddedilmesini veya ek öneriler yapılmasını sağlar. Yan yana karşılaştırmada bu pull request, dalınızda yaptığınız değişiklikleri koruyarak bunların `main` proje dalına uygulanmasını önerir. Pull request'ler hakkında daha fazla bilgi için "[Pull request'ler hakkında](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)" sayfasına bakın.

### :keyboard: Etkinlik: Pull request oluşturun

Commit işleminden sonra dalınıza yaptığınız son push işlemini ve **Compare & pull request** düğmesini gösteren bir mesaj görebilirsiniz.

![screenshot of message and button](/images/compare-and-pull-request.png)

Pull request'i otomatik oluşturmak için **Compare & pull request** seçeneğine tıklayın ve aşağıdaki 6. adıma geçin. Bu düğmeye tıklamazsanız, aşağıdaki talimatlar pull request'i elle kurmanızda size rehberlik eder.

1. Deponuzun üst menüsündeki **Pull requests** sekmesine tıklayın.
2. **New pull request** seçeneğine tıklayın.
3. **base:** açılır menüsünde **main** seçili olduğundan emin olun.
4. **compare:** açılır menüsünü seçip `my-first-branch` dalına tıklayın.

   ![screenshot showing both branch selections](/images/pull-request-branches.png)

5. **Create pull request** seçeneğine tıklayın.
6. Pull request'inize bir başlık girin. Varsayılan olarak başlık otomatik olarak dalınızın adı olur. Bu alıştırma için alanı `Add my first file` olarak düzenleyin.
7. Bir sonraki alan, yaptığınız değişikliklerin açıklamasını girmenize yardımcı olur. Şimdiye kadar yaptıklarınızı açıklayabilirsiniz. Hatırlatma: yeni bir dal oluşturduğunuz, bir dosya oluşturduğunuz ve commit yaptığınız.

   ![screenshot showing pull request](/images/Pull-request-description.png)

8. **Create pull request** seçeneğine tıklayın. Yeni pull request sayfanıza otomatik olarak yönlendirilirsiniz.
9. Yaklaşık 20 saniye bekleyip talimatları izlediğiniz bu sayfayı yenileyin. [GitHub Actions](https://docs.github.com/en/actions) bir sonraki adıma otomatik olarak geçiş yapacaktır.

> [!NOTE]
> Pull request sekmesinde GitHub Actions'ın çalıştığına dair bir gösterge görebilirsiniz! Aşağıdaki görsel, Action tamamlandıktan sonra pull request'inizde görebileceğiniz satırı örneklemektedir.
> 
> ![screenshot of an example of an actions line](/images/Actions-to-step-4.png)
