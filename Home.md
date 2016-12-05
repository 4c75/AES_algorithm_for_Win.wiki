Tests:

		cout <<"text fragment: "<< text_fragment<<endl;
		ShiftRows(text_fragment);
		SubBtyes(text_fragment,16);
		AddRoundKey(text_fragment, key);
		cout <<"after cryption: "<< text_fragment<<endl;

		AddRoundKey(text_fragment, key);
		SubBtyes_inversed(text_fragment,16);
		ShiftRows_inversed(text_fragment);
		cout <<"after decryption: " << text_fragment<<endl<<endl;


Results:

text fragment: Loti sarezgitais

after cryption: �����w����~�̹�

after decryption: Loti sarezgitais

text fragment:  un sifretais te

after cryption: �����w����~��{�

after decryption:  un sifretais te

text fragment: ksts, kurs var b

after cryption: ���K�I�I��
st���

after decryption: ksts, kurs var b

text fragment: ut jebkada garum

after cryption: ��1��I�uֆ�pt�
�

after decryption: ut jebkada garum