# OpenAPO
Open source APO (Windows Audio Processing Objects) 

## Background

The only source code for Windows APO sample programs available is the aforementioned sysvad in Windows-driver-samples, which poses the following issues:

1. Because it cannot be used under any license other than MS-PL, there are restrictions on modifying, publishing, and incorporating the source code into other projects.

2. Because the SwapAPO and DelayAPO samples contain both SFX (Stream Effect) and FX (Mode Effect) code, using these as references can often lead to complex code.

3. While Windows APO is an easy-to-debug user-mode driver and a useful architecture that is still being actively updated, it has not been widely adopted due to the lack of reference application examples.

The primary goal of this project is to address these issues and provide an APO driver sample that can be used as an introductory tool for engineering education and for a variety of other project applications.

OpenAPO is an MIT licensed project that runs as a Windows APO, realizing simple SFX (Stream Effect) functions like SwapAPO. In addition, as an application example, we will also show how to combine it with the CLAP (CLever Audio Plug-in) function.


Note: 
Chat-GPT's advice on the concept of this project will be presented separately in a [Japanese note](Japanesenote.md).
