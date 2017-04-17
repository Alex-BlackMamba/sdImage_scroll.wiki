1. 将源码copy到本地：git clone https://github.com/Bilibili/ijkplayer.git ijkplayer-ios 
2. 然后进入项目文件夹，执行init-ios.sh，这一步是去下载ffmepg：
cd ijkplayer-ios  
./init-ios.sh
3. 下载执行完成之后进入ios目录执行编译
  cd ios  
./compile-ffmpeg.sh clean  
./compile-ffmpeg.sh all 

lipo -create "/Users/ibm/Library/Developer/Xcode/DerivedData/IJKMediaPlayer-dknvihthpappjhabuxmpwebllrrt/Build/Products/Release-iphoneos/IJKMediaFramework.framework/IJKMediaFramework" "/Users/ibm/Library/Developer/Xcode/DerivedData/IJKMediaPlayer-dknvihthpappjhabuxmpwebllrrt/Build/Products/Release-iphonesimulator/IJKMediaFramework.framework/IJKMediaFramework" -output "/Users/ibm/Library/Developer/Xcode/DerivedData/IJKMediaPlayer-dknvihthpappjhabuxmpwebllrrt/Build/Products/IJKMediaFramework"