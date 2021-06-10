# **mediacodec编码数据来源：**
### 1、通过mediacodec创建一个surface，然后在surface上面作画，MediaCodec就能够自动的编码Surface中的“画作”,我们只需要从输出缓冲区取出编码完成之后的数据即可。
`Surface mInputSurface = mMediaCodec.createInputSurface();`
### 2、通过直接操作输入缓冲区。
`ByteBuffer[] inputBuffers = mediaCodec.getInputBuffers();`
# **mediacodec处理数据流程：**
### 1、mediacodec本身会提供输入和输出两个缓冲区。
`ByteBuffer[] inputBuffers = mediaCodec.getInputBuffers();`
`ByteBuffer[] outputBuffers = mediaCodec.getOutputBuffers();`
### 2、客户端获取到输入缓冲区的所有权之后，将需要处理的数据放进输入缓冲区。
### 3、mediacodec回收输入缓冲区的所有权，并从输入缓冲区中获取数据进行处理，将处理完成的数据放入输出缓冲区中。
### 4、当mediacodec处理完输入缓冲区中的数据之后，客户端获得输出缓冲区的权限，并从输出缓冲区中获取数据进行整理，整理完成之后，释放输出缓冲区全向。
## 循环反复