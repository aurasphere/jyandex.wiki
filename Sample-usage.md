## Create a client

    Jyandex client = new Jyandex(apiKey);

(you can get a free API key here).

## Translate text

Translate a sentence to Italian:

    client.translateText(textToTranslate, Language.ITALIAN);

If you know the original language, you can pass it as an argument for better results (otherwise the language will be guessed). In this case, we are translating an English sentence into Italian:

    client.translateText(textToTranslate, Language.ENGLISH, Language.ITALIAN);

## Detect language

Detect the language of a sentence:

    client.detectLanguage(textToDetect);

You can also pass a list of most-likely languages as hint:

    List<String> hint = Arrays.asList(Language.JAPANESE, Language.ITALIAN, Language.AFRIKAANS);
    client.detectLanguage(textToDetect, hint);

## Supported languages

Get a list of supported languages from Yandex in English:

    client.supportedLanguages();

If you want to display the list in another language (Italian in this case):

    client.supportedLanguages(Language.ITALIAN);
